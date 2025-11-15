# CSRF PoC Generator

A standalone Python tool to generate CSRF (Cross-Site Request Forgery) proof-of-concept HTML payloads from raw HTTP requests, similar to what Burp Pro or Caido provides.

## Features
- Parses raw HTTP requests (copy/paste from browser, Burp, Caido, etc.)
- Generates CSRF PoCs as HTML forms, Fetch API, or XMLHttpRequest
- No dependencies on Burp, Caido, or other proxies
- CLI interface

## Usage

1. **Capture a raw HTTP request** (from your browser or proxy)
2. **Save it to a file** (e.g., `request.txt`)
3. **Run the generator:**

```bash
chmod +x csrf_poc_generator.py
./csrf_poc_generator.py -f request.txt -o csrf_poc.html
```

- `-f` : Input file containing the raw HTTP request
- `-o` : Output HTML file for the PoC
- `-m` : (Optional) PoC method: `form` (default), `fetch`, or `xhr`

Example for Fetch method:
```bash
./csrf_poc_generator.py -f request.txt -o csrf_poc_fetch.html -m fetch
```

## Example HTTP Request
```
POST /api/update HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

param1=value1&param2=value2
```

## License
MIT 
