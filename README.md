
# 🛡️ HealthGuardian AI Sentinel

Advanced 3-Stage Medical Diagnostic AI. Fully optimized for Chrome and production deployment.

## 📤 GitHub Upload Methods

### Method A: Drag and Drop (Sabse Aasaan)
1. Create a new repository on [GitHub](https://github.com/new).
2. Click on the link **"uploading an existing file"**.
3. **Important Step**: Apne computer par saari files (`App.tsx`, `package.json`, `index.tsx`, etc.) aur **`services` folder** ko ek saath select karein.
4. Sabko ek saath browser mein drag kar dein. GitHub automatically folder structure (like `services/geminiService.ts`) ko preserve karega.
5. **Note**: Kisi main folder ke andar sab kuch daalkar upload na karein, balki saari items ko root level par rakhein.
6. Click **"Commit changes"**.

### Method B: Terminal (Advanced)
```bash
git init
git add .
git commit -m "Setup HealthGuardian with Services"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

## 🚀 Connect to Vercel
1. Go to [Vercel](https://vercel.com/new).
2. Import your GitHub repository.
3. **Crucial Step**: Go to **Environment Variables** section.
   - Add **Name**: `API_KEY`
   - Add **Value**: Your Gemini API Key from Google AI Studio.
4. Click **Deploy**.

## 🔬 AI Coverage
- Cardiovascular (Heart)
- Respiratory (Lungs)
- Metabolic (Diabetes/Thyroid)
- Neurological
- Infectious Diseases

## 🏥 Disclaimer
This tool is for educational purposes. Always consult a real doctor for medical emergencies.
