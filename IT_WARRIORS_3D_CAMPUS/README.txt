# IT WARRIORS Smart Campus Portal

## What's included
- The original IT WARRIORS Streamlit app and its existing features are retained.
- Added a new **3D Campus View** menu item.
- The supplied JITS interactive 3D campus HTML is embedded in `it_warriors_app.py`, so the app remains a single Python code file.
- Existing **Campus Map** remains available separately.

## Run on Windows (Command Prompt)
1. Extract this ZIP file.
2. Open the extracted `it_warriors_3d_campus` folder.
3. Click the folder address bar, type `cmd`, and press Enter.
4. Run:

   ```bat
   py -m pip install -r requirements.txt
   py -m streamlit run it_warriors_app.py
   ```

5. Streamlit will show a local URL, usually `http://localhost:8501`. Open it in your browser.
6. Sign in, then choose **3D Campus View** from the left menu.

## Important notes
- Your app data files (CSV/JSON) and `uploads` folder are created beside the Python file when the app runs.
- Keep the app folder backed up; it contains student records and uploaded images.
- Email alerts require SMTP environment variables. OpenAI-powered answers require `OPENAI_API_KEY`.
- The 3D model is the supplied illustrative scene, not a verified survey map or live 360-degree campus photography. Check building names/positions against official JITS information.
