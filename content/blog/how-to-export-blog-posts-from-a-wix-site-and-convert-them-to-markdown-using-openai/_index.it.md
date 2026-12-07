---
title: "Esportare post del blog Wix in Markdown con OpenAI"
date: 2025-06-24
description: "Automatizza l'esportazione del blog Wix con Python, Selenium e OpenAI. Estrai contenuti dinamici, scarica immagini e converti HTML in Markdown pulito per Hugo o Jekyll."
keywords: ["esportazione blog Wix", "convertire HTML in markdown", "conversione markdown OpenAI", "wix in markdown", "migrazione blog SEO", "migrazione wix a hugo", "scraper beautifulsoup", "rendering HTML selenium", "automazione API OpenAI", "migrare wix a sito statico", "scraper blog wix python"]
tags: ["wix", "markdown", "migrazione blog", "openai", "scraping", "beautifulsoup", "selenium", "automazione", "SEO", "tutorial"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

## Perché esportare i post del blog da Wix?

**In breve:** Questa guida mostra come esportare i post del blog Wix in Markdown usando tre script Python: un runner di setup, uno scraper basato su Selenium e un convertitore HTML-in-Markdown alimentato da OpenAI. Il risultato sono file Markdown puliti e portabili pronti per Hugo, Jekyll o qualsiasi generatore di siti statici.

Wix non offre un'esportazione nativa del blog in Markdown. Se stai migrando a un generatore di siti statici come Hugo o Jekyll, devi effettuare lo scraping delle pagine renderizzate, estrarre il contenuto e convertirlo. Questo tutorial automatizza l'intero processo usando **Python, Selenium, BeautifulSoup** e l'**API GPT di OpenAI**.

La pipeline usa tre script:

- `fetch_blog_posts.sh` — configura l'ambiente ed esegue la pipeline
- `parse_blog_sitemap.py` — renderizza le pagine con Selenium, estrae il contenuto, scarica le immagini
- `generate_md.py` — converte HTML in Markdown tramite OpenAI

## Passo 1: Configurare l'ambiente

Crea `fetch_blog_posts.sh` per gestire il controllo di Python, la configurazione dell'ambiente virtuale, l'installazione delle dipendenze e l'esecuzione della pipeline.

```bash
#!/bin/bash

# setup_blog_scraper.sh
# Usage: bash setup_blog_scraper.sh

echo "🔍 Checking Python installation..."
if ! command -v python3 &> /dev/null; then
    echo "❌ Python 3 is not installed. Please install Python 3 and try again."
    exit 1
fi

echo "✅ Python 3 found: $(python3 --version)"

VENV_DIR=".venv"
if [ ! -d "$VENV_DIR" ]; then
    echo "📁 Creating virtual environment in $VENV_DIR..."
    python3 -m venv "$VENV_DIR"
else
    echo "✅ Virtual environment already exists."
fi

echo "⚙️ Activating virtual environment..."
source "$VENV_DIR/bin/activate"

echo "📦 Installing dependencies..."
pip install --upgrade pip
pip install beautifulsoup4 lxml selenium webdriver-manager

echo "🚀 Running blog sitemap parser..."
python3 parse_blog_sitemap.py

deactivate
```

## Passo 2: Scraping ed estrazione del contenuto del blog

`parse_blog_sitemap.py` fa il lavoro pesante:

1. Recupera l'XML della sitemap per individuare tutti gli URL dei post del blog
2. Renderizza ogni pagina con **Selenium** (necessario perché il contenuto di Wix viene caricato dinamicamente)
3. Estrae il `<div id="content-wrapper">` per isolare il contenuto dell'articolo
4. Scarica tutte le immagini in locale e aggiorna gli attributi `src`
5. Salva l'HTML pulito come `_index.html`
6. Richiama il convertitore Markdown

**Perché Selenium invece di requests?** Wix renderizza il contenuto con JavaScript. Una semplice richiesta HTTP restituisce un guscio vuoto. Selenium esegue un browser Chrome headless per ottenere l'HTML completamente renderizzato.

```python
#!/usr/bin/env python3
import os
import re
import time
import xml.etree.ElementTree as ET
from urllib.parse import urlparse
from bs4 import BeautifulSoup
import urllib.request
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.chrome.service import Service as ChromeService
from webdriver_manager.chrome import ChromeDriverManager

# === CONFIG ===
SITEMAP_URL = "https://www.everappz.com/blog-posts-sitemap.xml"
BASE_OUTPUT_DIR = "downloads"
GPT_CONVERTER_SCRIPT = "generate_md.py"

# === UTILITIES ===

def fetch_rendered_html(url):
    options = Options()
    options.add_argument("--headless")
    options.add_argument("--disable-gpu")
    options.add_argument("--no-sandbox")
    options.add_argument("--disable-dev-shm-usage")
    options.add_argument("--window-size=1920,1080")
    driver = webdriver.Chrome(service=ChromeService(ChromeDriverManager().install()), options=options)
    try:
        driver.get(url)
        time.sleep(3)
        return driver.page_source
    finally:
        driver.quit()

def sanitize_filename(filename):
    return re.sub(r'[<>:"/\\\\|?*]', '_', filename)

def get_last_path_components(url, levels=2):
    parts = urlparse(url).path.strip("/").split("/")
    return os.path.join(*parts[-levels:])

def download_image(img_url, dest_folder):
    try:
        parsed = urlparse(img_url)
        filename = os.path.basename(parsed.path)
        dest_path = os.path.join(dest_folder, filename)
        print(f"📥 Downloading image: {img_url}")
        urllib.request.urlretrieve(img_url, dest_path)
        return filename
    except Exception as e:
        print(f"⚠️ Failed to download image: {img_url} - {e}")
        return None

def extract_content_wrapper(html):
    soup = BeautifulSoup(html, "html.parser")
    wrapper = soup.find("div", id="content-wrapper")
    return str(wrapper) if wrapper else ""

def update_image_sources(content_html, folder):
    from urllib.parse import urlparse
    soup = BeautifulSoup(content_html, "html.parser")

    for img in soup.find_all("img"):
        src = img.get("data-pin-media") or img.get("src")
        if src:
            try:
                parsed = urlparse(src)
                filename = os.path.basename(parsed.path)
                dest_path = os.path.join(folder, filename)
                print(f"📥 Downloading image: {src}")
                urllib.request.urlretrieve(src, dest_path)
                img["src"] = filename  # Update src to local path
            except Exception as e:
                print(f"⚠️ Failed to download image: {src} - {e}")
    return str(soup)
    
def parse_sitemap_and_process():
    os.makedirs(BASE_OUTPUT_DIR, exist_ok=True)
    sitemap_xml = urllib.request.urlopen(SITEMAP_URL).read()
    root = ET.fromstring(sitemap_xml)

    url_elems = root.findall("{http://www.sitemaps.org/schemas/sitemap/0.9}url")
    print(f"🔎 Total URLs found: {len(url_elems)}")

    for url_elem in url_elems:
        loc_elem = url_elem.find("{http://www.sitemaps.org/schemas/sitemap/0.9}loc")
        if loc_elem is not None:
            page_url = loc_elem.text.strip()
            print(f"\n🔗 Processing: {page_url}")
            try:
                subpath = get_last_path_components(page_url)
                folder_path = os.path.join(BASE_OUTPUT_DIR, subpath)
                os.makedirs(folder_path, exist_ok=True)

                html = fetch_rendered_html(page_url)
                wrapper_html = extract_content_wrapper(html)

                if not wrapper_html:
                    print(f"❌ No <div id='content-wrapper'> found in {page_url}")
                    continue

                updated_html = update_image_sources(wrapper_html, folder_path)

                index_html_path = os.path.join(folder_path, "_index.html")
                with open(index_html_path, "w", encoding="utf-8") as f:
                    f.write(updated_html)
                print(f"✅ Saved: {index_html_path}")

                # Optional: call markdown converter
                os.system(f"python3 {GPT_CONVERTER_SCRIPT} \"{index_html_path}\"")

            except Exception as e:
                print(f"❌ Failed to process {page_url}: {e}")

if __name__ == "__main__":
    parse_sitemap_and_process()
```

## Passo 3: Convertire HTML in Markdown con OpenAI

`generate_md.py` legge ogni file `_index.html`, invia il contenuto all'API Chat di OpenAI e scrive il Markdown risultante.

```python
#!/usr/bin/env python3
import os
import sys
import json
import time
import random
import urllib.request
import urllib.error
from bs4 import BeautifulSoup

# === CONFIGURATION ===
API_MODEL = "gpt-4o"
API_KEY_FILE = "OPENAI_API_KEY.TXT"
DISABLE_API_REQUESTS = False

def read_openai_api_key():
    with open(API_KEY_FILE, "r", encoding="utf-8") as f:
        return f.read().strip()

def call_openai_to_convert_to_markdown(html_content, api_key=None):
    if DISABLE_API_REQUESTS:
        return html_content

    if api_key is None:
        api_key = read_openai_api_key()

    time.sleep(round(random.uniform(1.0, 2.0), 2))

    system_prompt = (
        "You are a tool that converts HTML content from blog posts into well-structured Markdown (.md) format. "
        "Convert all visible text content and replace all <img> tags with Markdown image syntax using their local filenames. "
        "Retain the content hierarchy using proper markdown headers, and preserve paragraph structure. "
        "Make sure image alt attributes (if any) are preserved as the alt text in the markdown image syntax."
    )

    data = {
        "model": API_MODEL,
        "temperature": 0.3,
        "messages": [
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": html_content}
        ]
    }

    request = urllib.request.Request(
        "https://api.openai.com/v1/chat/completions",
        data=json.dumps(data).encode("utf-8"),
        headers={
            "Authorization": f"Bearer {api_key}",
            "Content-Type": "application/json"
        }
    )

    try:
        with urllib.request.urlopen(request) as response:
            result = json.load(response)
            markdown = result["choices"][0]["message"]["content"].strip()
            return markdown
    except Exception as e:
        print(f"❌ OpenAI API request failed: {e}")
        return ""

def extract_html_content(file_path):
    with open(file_path, "r", encoding="utf-8") as f:
        html = f.read()
    soup = BeautifulSoup(html, "html.parser")
    return soup.prettify()

def write_markdown_file(output_path, markdown_text):
    with open(output_path, "w", encoding="utf-8") as f:
        f.write(markdown_text)
    print(f"✅ Markdown saved to {output_path}")

def main():
    if len(sys.argv) != 2:
        print("Usage: python3 generate_md.py path/to/_index.html")
        return

    html_file = sys.argv[1]
    if not os.path.exists(html_file):
        print(f"❌ File not found: {html_file}")
        return

    print(f"🔍 Converting HTML to Markdown: {html_file}")
    html_content = extract_html_content(html_file)
    markdown = call_openai_to_convert_to_markdown(html_content)
    if markdown:
        md_path = os.path.join(os.path.dirname(html_file), "_index.md")
        write_markdown_file(md_path, markdown)

if __name__ == "__main__":
    main()

```

## Struttura delle cartelle di output

Dopo l'esecuzione della pipeline, ogni post del blog ha la sua cartella:

```
downloads/
  your-post-title/
    _index.html      # HTML estratto e pulito
    _index.md         # Markdown convertito
    image1.png        # Immagini scaricate
    image2.png
```

## Configurazione della chiave API di OpenAI

Salva la tua chiave API in un file chiamato `OPENAI_API_KEY.TXT` nella directory dello script:

```text
sk-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

## Eseguire la pipeline completa

```bash
bash fetch_blog_posts.sh
```

Questo singolo comando configura l'ambiente, effettua lo scraping di tutti i post del blog dalla sitemap, scarica le immagini e converte tutto in Markdown.

## Contribuisci al progetto

Il progetto è open source. Segnalazioni di bug, suggerimenti di funzionalità e pull request sono benvenuti.

{{< cards cols="1" >}}
  {{< ls-card link="https://github.com/everappz/wix-blog-export" title="Progetto su GitHub" icon="github" tag="open source" >}}
{{< /cards >}}

---

## Domande frequenti

{{% ls-details title="Perché non posso semplicemente usare `requests` per lo scraping dei post Wix?" closed="true" %}}
Wix renderizza il contenuto dinamicamente con JavaScript. Una richiesta HTTP standard restituisce un guscio di pagina vuoto. Selenium esegue un browser headless per ottenere l'HTML completamente renderizzato.
{{% /ls-details %}}

{{% ls-details title="Funziona con qualsiasi blog Wix?" closed="true" %}}
Sì. Lo scraper legge l'XML della sitemap del blog e processa ogni URL. Devi solo aggiornare la variabile `SITEMAP_URL` in `parse_blog_sitemap.py` in modo che punti alla sitemap del tuo sito.
{{% /ls-details %}}

{{% ls-details title="Quale modello OpenAI viene usato?" closed="true" %}}
Lo script usa GPT-4o per impostazione predefinita. Puoi cambiare la variabile `API_MODEL` in `generate_md.py` per usare un modello diverso.
{{% /ls-details %}}

{{% ls-details title="Posso usare questo per migrare da Wix a Hugo?" closed="true" %}}
Sì. L'output è Markdown standard con percorsi immagine locali, che funziona direttamente con Hugo, Jekyll, Astro e altri generatori di siti statici. Aggiungi il front matter ai file `_index.md` generati per completare la migrazione.
{{% /ls-details %}}

{{% ls-details title="Quanto costa l'API OpenAI per questo?" closed="true" %}}
Il costo dipende dal numero e dalla lunghezza dei tuoi post. Un blog tipico con 50 post di lunghezza media costa pochi dollari di utilizzo API con GPT-4o.
{{% /ls-details %}}

{{% ls-details title="Questo strumento è open source?" closed="true" %}}
Sì. Il codice sorgente completo è disponibile su [GitHub](https://github.com/everappz/wix-blog-export) con licenza open source.
{{% /ls-details %}}
