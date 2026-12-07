---
title: "Izvezite Wix blog postove u Markdown s OpenAI"
date: 2025-06-24
description: "Automatizirajte izvoz Wix bloga koristeći Python, Selenium i OpenAI. Izvucite dinamički sadržaj, preuzmite slike i pretvorite HTML u čisti Markdown za Hugo ili Jekyll."
keywords: ["izvoz Wix bloga", "pretvorba HTML u markdown", "OpenAI pretvorba u markdown", "wix u markdown", "SEO migracija bloga", "wix u hugo migracija", "beautifulsoup scraper", "selenium renderiranje HTML", "OpenAI API automatizacija", "migracija wix na statičku stranicu", "wix blog scraper python"]
tags: ["wix", "markdown", "migracija bloga", "openai", "scraping", "beautifulsoup", "selenium", "automatizacija", "SEO", "vodič"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

## Zašto izvoziti blog postove s Wixa?

**Ukratko:** Ovaj vodič pokazuje kako izvesti Wix blog postove u Markdown koristeći tri Python skripte: pokretač za postavljanje, Selenium-bazirani scraper i OpenAI-pokretan pretvarač HTML-u-Markdown. Rezultat su čiste, prenosive Markdown datoteke spremne za Hugo, Jekyll ili bilo koji generator statičkih stranica.

Wix ne nudi izvorni izvoz bloga u Markdown. Ako migrirate na generator statičkih stranica poput Huga ili Jekyla, trebate scrapati renderirane stranice, izvući sadržaj i pretvoriti ga. Ovaj vodič automatizira cijeli proces koristeći **Python, Selenium, BeautifulSoup** i **OpenAI GPT API**.

Pipeline koristi tri skripte:

- `fetch_blog_posts.sh` — postavlja okruženje i pokreće pipeline
- `parse_blog_sitemap.py` — renderira stranice sa Seleniumom, izvlači sadržaj, preuzima slike
- `generate_md.py` — pretvara HTML u Markdown putem OpenAI

## Korak 1: Postavite okruženje

Izradite `fetch_blog_posts.sh` koji provjerava Python, postavlja virtualno okruženje, instalira ovisnosti i pokreće pipeline.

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

## Korak 2: Scrapajte i izvucite sadržaj bloga

`parse_blog_sitemap.py` obavlja glavni posao:

1. Dohvaća sitemap XML kako bi pronašao sve URL-ove blog postova
2. Renderira svaku stranicu sa **Seleniumom** (potrebno jer se Wix sadržaj učitava dinamički)
3. Izvlači `<div id="content-wrapper">` kako bi izdvojio sadržaj članka
4. Preuzima sve slike lokalno i ažurira atribute `src`
5. Sprema očišćeni HTML kao `_index.html`
6. Poziva pretvarač u Markdown

**Zašto Selenium umjesto requests?** Wix renderira sadržaj JavaScriptom. Jednostavan HTTP zahtjev vraća praznu ljusku stranice. Selenium pokreće headless Chrome preglednik kako bi dobio potpuno renderirani HTML.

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

## Korak 3: Pretvorite HTML u Markdown s OpenAI

`generate_md.py` čita svaku `_index.html` datoteku, šalje sadržaj OpenAI Chat API-ju i zapisuje rezultirajući Markdown.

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

## Struktura izlaznih mapa

Nakon pokretanja pipelinea svaki blog post dobiva vlastitu mapu:

```
downloads/
  your-post-title/
    _index.html      # Izvučeni i očišćeni HTML
    _index.md         # Pretvoreni Markdown
    image1.png        # Preuzete slike
    image2.png
```

## Postavljanje OpenAI API ključa

Spremite svoj API ključ u datoteku pod nazivom `OPENAI_API_KEY.TXT` u direktoriju skripte:

```text
sk-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

## Pokrenite cijeli pipeline

```bash
bash fetch_blog_posts.sh
```

Ova jedna naredba postavlja okruženje, scrapa sve blog postove iz sitemapa, preuzima slike i sve pretvara u Markdown.

## Doprinesite projektu

Projekt je otvorenog koda. Prijave grešaka, prijedlozi značajki i pull requestovi su dobrodošli.

{{< cards cols="1" >}}
  {{< ls-card link="https://github.com/everappz/wix-blog-export" title="Projekt na GitHubu" icon="github" tag="open source" >}}
{{< /cards >}}

---

## Često postavljana pitanja

{{% ls-details title="Zašto ne mogu jednostavno koristiti `requests` za scrapanje Wix blog postova?" closed="true" %}}
Wix renderira sadržaj dinamički JavaScriptom. Standardni HTTP zahtjev vraća praznu ljusku stranice. Selenium pokreće headless preglednik kako bi dobio potpuno renderirani HTML.
{{% /ls-details %}}

{{% ls-details title="Radi li ovo s bilo kojim Wix blogom?" closed="true" %}}
Da. Scraper čita XML sitemapa bloga i obrađuje svaki URL. Samo trebate ažurirati varijablu `SITEMAP_URL` u `parse_blog_sitemap.py` tako da upućuje na sitemap vaše stranice.
{{% /ls-details %}}

{{% ls-details title="Koji OpenAI model se koristi?" closed="true" %}}
Skripta koristi GPT-4o prema zadanim postavkama. Možete promijeniti varijablu `API_MODEL` u `generate_md.py` kako biste koristili drugi model.
{{% /ls-details %}}

{{% ls-details title="Mogu li ovo koristiti za migraciju s Wixa na Hugo?" closed="true" %}}
Da. Izlaz je standardni Markdown s lokalnim putanjama slika, koji radi izravno s Hugom, Jekyllom, Astrom i drugim generatorima statičkih stranica. Dodajte front matter u generirane `_index.md` datoteke kako biste dovršili migraciju.
{{% /ls-details %}}

{{% ls-details title="Koliko košta OpenAI API za ovo?" closed="true" %}}
Cijena ovisi o broju i duljini vaših blog postova. Tipičan blog s 50 postova umjerene duljine košta nekoliko dolara korištenja API-ja s GPT-4o.
{{% /ls-details %}}

{{% ls-details title="Je li ovaj alat otvorenog koda?" closed="true" %}}
Da. Potpuni izvorni kod dostupan je na [GitHubu](https://github.com/everappz/wix-blog-export) pod licencom otvorenog koda.
{{% /ls-details %}}
