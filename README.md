# PhishRadar

A rule-based phishing and scam message checker that runs in your browser. It understands English, German, Arabic and Franco Arabic.

## How to use it

Download `index.html` and open it in a browser. Paste a message and press **Check Now**.

## How it works

The message is matched against rules for:

- requests for passwords, codes or card details
- account threats
- prizes and money
- pressure to act quickly
- requests to click, log in or call
- links, especially suspicious ones

Each match adds to a score, which gives one of three results: likely a scam, be careful, or no warning signs found. Your message is not sent anywhere.

## Limits

This is a learning project. Rules can miss new or cleverly written scams and can flag normal messages. "No warning signs found" does not mean a message is safe.

## Next step

Add AI analysis through a small server, so that no API key is exposed in the page.
