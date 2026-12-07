---
title: "Wix blogbejegyzések exportálása Markdownba OpenAI-val"
date: 2025-06-24
description: "Automatizálja a Wix blog exportálását Python, Selenium és OpenAI segítségével. Dinamikus tartalom kinyerése, képek letöltése és HTML konvertálása tiszta Markdownba Hugo vagy Jekyll számára."
keywords: ["Wix blog export", "HTML markdown konvertálás", "OpenAI markdown konverzió", "wix markdownba", "SEO blog migráció", "wix hugo migráció", "beautifulsoup scraper", "selenium HTML renderelés", "OpenAI API automatizálás", "wix statikus oldalra migrálás", "wix blog scraper python"]
tags: ["wix", "markdown", "blog migráció", "openai", "scraping", "beautifulsoup", "selenium", "automatizálás", "SEO", "útmutató"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

## Miért exportáljunk blogbejegyzéseket a Wixből?

**Összefoglalva:** Ez az útmutató bemutatja, hogyan exportálhatja a Wix blogbejegyzéseket Markdownba három Python szkript segítségével: egy beállítási futó, egy Selenium-alapú scraper és egy OpenAI-hajtotta HTML-Markdown konverter. Az eredmény tiszta, hordozható Markdown fájlok, amelyek készen állnak Hugo, Jekyll vagy bármely statikus oldalgenerátor számára.

A Wix nem kínál natív blog exportálást Markdownba. Ha statikus oldalgenerátorra, például Hugóra vagy Jekyllre migrál, scrapelnie kell a renderelt oldalakat, ki kell nyernie a tartalmat, és konvertálnia kell. Ez az útmutató automatizálja az egész folyamatot **Python, Selenium, BeautifulSoup** és **OpenAI GPT API** használatával.

A pipeline három szkriptet használ:

- `fetch_blog_posts.sh` — beállítja a környezetet és futtatja a pipeline-t
- `parse_blog_sitemap.py` — oldalakat renderel Seleniummal, tartalmat nyer ki, képeket tölt le
- `generate_md.py` — HTML-t konvertál Markdownba OpenAI-n keresztül

## 1. lépés: Környezet beállítása

Hozza létre a `fetch_blog_posts.sh` fájlt, amely elvégzi a Python ellenőrzését, a virtuális környezet beállítását, a függőségek telepítését és a pipeline futtatását.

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

## 2. lépés: Blog tartalom scrape-elése és kinyerése

`parse_blog_sitemap.py` végzi a nehéz munkát:

1. Lekéri a sitemap XML-t, hogy megtalálja az összes blogbejegyzés URL-jét
2. Minden oldalt **Selenium**-mal renderel (erre azért van szükség, mert a Wix tartalma dinamikusan töltődik be)
3. Kinyeri a `<div id="content-wrapper">` elemet, hogy elkülönítse a cikk tartalmát
4. Helyben letölti az összes képet, és frissíti az `src` attribútumokat
5. A tisztított HTML-t `_index.html` néven menti
6. Meghívja a Markdown konvertert

**Miért Selenium és nem requests?** A Wix JavaScripttel rendereli a tartalmat. Egy egyszerű HTTP kérés üres oldalhéjat ad vissza. A Selenium headless Chrome böngészőt futtat, hogy megkapja a teljesen renderelt HTML-t.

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

## 3. lépés: HTML konvertálása Markdownba OpenAI-val

`generate_md.py` beolvassa az `_index.html` fájlokat, elküldi a tartalmat az OpenAI Chat API-nak, és kiírja az eredményül kapott Markdownt.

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

## Kimeneti mappastruktúra

A pipeline futtatása után minden blogbejegyzés saját mappát kap:

```
downloads/
  your-post-title/
    _index.html      # Kinyert és tisztított HTML
    _index.md         # Konvertált Markdown
    image1.png        # Letöltött képek
    image2.png
```

## OpenAI API-kulcs beállítása

Mentse el az API-kulcsát egy `OPENAI_API_KEY.TXT` nevű fájlba a szkript mappájában:

```text
sk-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

## Teljes pipeline futtatása

```bash
bash fetch_blog_posts.sh
```

Ez az egyetlen parancs beállítja a környezetet, a sitemapből scrapeli az összes blogbejegyzést, letölti a képeket, és mindent Markdownba konvertál.

## Hozzájárulás a projekthez

A projekt nyílt forráskódú. Szívesen fogadjuk a hibajelentéseket, a funkciójavaslatokat és a pull requesteket.

{{< cards cols="1" >}}
  {{< ls-card link="https://github.com/everappz/wix-blog-export" title="Projekt a GitHubon" icon="github" tag="open source" >}}
{{< /cards >}}

---

## Gyakran ismételt kérdések

{{% ls-details title="Miért nem használhatom egyszerűen a `requests`-et a Wix blogbejegyzések scrape-eléséhez?" closed="true" %}}
A Wix dinamikusan rendereli a tartalmat JavaScripttel. Egy standard HTTP kérés üres oldalhéjat ad vissza. A Selenium headless böngészőt futtat a teljesen renderelt HTML-ért.
{{% /ls-details %}}

{{% ls-details title="Működik ez bármely Wix bloggal?" closed="true" %}}
Igen. A scraper beolvassa a blog sitemap XML-jét, és feldolgozza az összes URL-t. Csak frissítse a `SITEMAP_URL` változót a `parse_blog_sitemap.py` fájlban, hogy az Ön webhelyének sitemapjére mutasson.
{{% /ls-details %}}

{{% ls-details title="Melyik OpenAI modellt használja?" closed="true" %}}
A szkript alapértelmezetten GPT-4o-t használ. Más modell használatához módosíthatja az `API_MODEL` változót a `generate_md.py` fájlban.
{{% /ls-details %}}

{{% ls-details title="Használhatom ezt Wixről Hugóra való migrációhoz?" closed="true" %}}
Igen. A kimenet standard Markdown helyi képútvonalakkal, amely közvetlenül működik Hugóval, Jekyllel, Astroval és más statikus oldalgenerátorokkal. A migráció befejezéséhez adjon front mattert a generált `_index.md` fájlokhoz.
{{% /ls-details %}}

{{% ls-details title="Mennyibe kerül ehhez az OpenAI API?" closed="true" %}}
A költség az Ön blogbejegyzéseinek számától és hosszától függ. Egy tipikus, 50 közepes hosszúságú bejegyzést tartalmazó blog néhány dollárba kerül API-használatban GPT-4o-val.
{{% /ls-details %}}

{{% ls-details title="Nyílt forráskódú ez az eszköz?" closed="true" %}}
Igen. A teljes forráskód elérhető a [GitHubon](https://github.com/everappz/wix-blog-export) nyílt forráskódú licenc alatt.
{{% /ls-details %}}
