---
title: "Ekspor Postingan Blog Wix ke Markdown dengan OpenAI"
date: 2025-06-24
description: "Otomasi ekspor blog Wix menggunakan Python, Selenium, dan OpenAI. Ekstrak konten dinamis, unduh gambar, dan konversi HTML ke Markdown bersih untuk Hugo atau Jekyll."
keywords: ["ekspor blog Wix", "konversi HTML ke markdown", "konversi markdown OpenAI", "wix ke markdown", "migrasi blog SEO", "migrasi wix ke hugo", "scraper beautifulsoup", "render HTML selenium", "otomasi API OpenAI", "migrasi wix ke situs statis", "scraper blog wix python"]
tags: ["wix", "markdown", "migrasi blog", "openai", "scraping", "beautifulsoup", "selenium", "otomasi", "SEO", "tutorial"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

## Mengapa Mengekspor Postingan Blog dari Wix?

**Ringkasan:** Panduan ini menunjukkan cara mengekspor postingan blog Wix ke Markdown menggunakan tiga skrip Python: runner setup, scraper berbasis Selenium, dan konverter HTML-ke-Markdown yang didukung OpenAI. Hasilnya adalah file Markdown bersih dan portabel yang siap untuk Hugo, Jekyll, atau generator situs statis apa pun.

Wix tidak menawarkan ekspor blog native ke Markdown. Jika Anda bermigrasi ke generator situs statis seperti Hugo atau Jekyll, Anda perlu meng-scrape halaman yang dirender, mengekstrak konten, dan mengonversinya. Tutorial ini mengotomasi seluruh proses menggunakan **Python, Selenium, BeautifulSoup**, dan **API GPT OpenAI**.

Pipeline menggunakan tiga skrip:

- `fetch_blog_posts.sh` — menyiapkan lingkungan dan menjalankan pipeline
- `parse_blog_sitemap.py` — merender halaman dengan Selenium, mengekstrak konten, mengunduh gambar
- `generate_md.py` — mengonversi HTML ke Markdown melalui OpenAI

## Langkah 1: Siapkan Lingkungan

Buat `fetch_blog_posts.sh` untuk menangani pemeriksaan Python, penyiapan lingkungan virtual, instalasi dependensi, dan eksekusi pipeline.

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

## Langkah 2: Scrape dan Ekstrak Konten Blog

`parse_blog_sitemap.py` melakukan pekerjaan beratnya:

1. Mengambil XML sitemap untuk menemukan semua URL postingan blog
2. Merender setiap halaman dengan **Selenium** (diperlukan karena konten Wix dimuat secara dinamis)
3. Mengekstrak `<div id="content-wrapper">` untuk memisahkan konten artikel
4. Mengunduh semua gambar secara lokal dan memperbarui atribut `src`
5. Menyimpan HTML yang sudah dibersihkan sebagai `_index.html`
6. Memanggil konverter Markdown

**Mengapa Selenium dan bukan requests?** Wix merender konten dengan JavaScript. Permintaan HTTP sederhana hanya mengembalikan kerangka halaman kosong. Selenium menjalankan browser Chrome headless untuk mendapatkan HTML yang dirender sepenuhnya.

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

## Langkah 3: Konversi HTML ke Markdown dengan OpenAI

`generate_md.py` membaca setiap file `_index.html`, mengirim kontennya ke API Chat OpenAI, dan menulis Markdown yang dihasilkan.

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

## Struktur Folder Output

Setelah pipeline dijalankan, setiap postingan blog mendapatkan foldernya sendiri:

```
downloads/
  your-post-title/
    _index.html      # HTML yang diekstrak dan dibersihkan
    _index.md         # Markdown hasil konversi
    image1.png        # Gambar yang diunduh
    image2.png
```

## Penyiapan Kunci API OpenAI

Simpan kunci API Anda dalam file bernama `OPENAI_API_KEY.TXT` di direktori skrip:

```text
sk-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

## Jalankan Pipeline Lengkap

```bash
bash fetch_blog_posts.sh
```

Satu perintah ini menyiapkan lingkungan, meng-scrape semua postingan blog dari sitemap, mengunduh gambar, dan mengonversi semuanya ke Markdown.

## Berkontribusi pada Proyek

Proyek ini bersifat open source. Laporan bug, saran fitur, dan pull request sangat kami harapkan.

{{< cards cols="1" >}}
  {{< ls-card link="https://github.com/everappz/wix-blog-export" title="Proyek di GitHub" icon="github" tag="open source" >}}
{{< /cards >}}

---

## Pertanyaan yang Sering Diajukan

{{% ls-details title="Mengapa tidak bisa menggunakan `requests` untuk meng-scrape postingan blog Wix?" closed="true" %}}
Wix merender konten secara dinamis dengan JavaScript. Permintaan HTTP standar mengembalikan shell halaman kosong. Selenium menjalankan browser headless untuk mendapatkan HTML yang sepenuhnya dirender.
{{% /ls-details %}}

{{% ls-details title="Apakah ini berfungsi dengan blog Wix mana pun?" closed="true" %}}
Ya. Scraper membaca XML sitemap blog dan memproses setiap URL. Anda hanya perlu memperbarui variabel `SITEMAP_URL` di `parse_blog_sitemap.py` agar mengarah ke sitemap situs Anda.
{{% /ls-details %}}

{{% ls-details title="Model OpenAI mana yang digunakan?" closed="true" %}}
Skrip menggunakan GPT-4o secara default. Ubah variabel `API_MODEL` di `generate_md.py` untuk model berbeda.
{{% /ls-details %}}

{{% ls-details title="Bisakah menggunakan ini untuk migrasi dari Wix ke Hugo?" closed="true" %}}
Ya. Output-nya adalah Markdown standar dengan path gambar lokal, yang berfungsi langsung dengan Hugo, Jekyll, Astro, dan generator situs statis lainnya. Tambahkan front matter ke file `_index.md` yang dihasilkan untuk menyelesaikan migrasi.
{{% /ls-details %}}

{{% ls-details title="Berapa biaya API OpenAI untuk ini?" closed="true" %}}
Biaya tergantung pada jumlah dan panjang postingan blog Anda. Blog khas dengan 50 postingan panjang sedang menghabiskan beberapa dolar penggunaan API dengan GPT-4o.
{{% /ls-details %}}

{{% ls-details title="Apakah alat ini open source?" closed="true" %}}
Ya. Kode sumber lengkap tersedia di [GitHub](https://github.com/everappz/wix-blog-export) di bawah lisensi open source.
{{% /ls-details %}}
