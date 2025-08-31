# Learningplan Assistant (Fixed version)

En simpel app til at skrive tekst og få læringsforslag via OpenAI GPT.

## Lokalt setup
1. Installer dependencies:
   ```bash
   npm install
   ```

2. Lav en `.env` fil med:
   ```
   OPENAI_API_KEY=din_nøgle
   PORT=3000
   ```

3. Start app:
   ```bash
   npm start
   ```

4. Åbn [http://localhost:3000](http://localhost:3000)

## Deploy til Render
1. Push til GitHub.
2. Opret ny **Web Service** på [https://render.com](https://render.com).
3. Vælg repo.
4. Tilføj `OPENAI_API_KEY` under **Environment Variables**.
5. Deploy 🚀
