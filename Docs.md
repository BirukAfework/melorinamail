# Python Bulk Email Sender (v2.1)

## What is it?
This is a robust Python-based tool for sending emails either individually or in bulk. It supports both plain text and rich HTML formats and includes built-in rate limiting to ensure secure and reliable delivery.

## Why do we need it?
- **Efficiency**: Automate the process of sending emails to multiple recipients.
- **Versatility**: Easily switch between plain text and HTML messages.
- **Security**: Uses secure SMTP connections with TLS.
- **Bulk Processing**: Load recipient lists from files for mass communication.

## How to Install
1. **Prerequisites**: Ensure you have Python 3.x installed.
2. **Clone/Download**: Save the project files to your local machine.
3. **Virtual Environment**: It is recommended to use a virtual environment.
   ```bash
   python -m venv .venv
   .\.venv\Scripts\activate
   ```
4. **Dependencies**: This tool uses standard Python libraries, so no external packages are required by default. However, a `requirements.txt` is provided for future extensions.
   ```bash
   pip install -r requirements.txt
   ```

## How to Use
1. **Run the Script**:
   ```bash
   python melorinamail
   ```
2. **Follow Prompts**:
   - Choose between Single or Batch mode.
   - Select the content source (txt, html, or manual).
   - **New**: Choose to enable or disable tracking for HTML emails.
   - Review the summary and confirm sending.

### For Unix-like Systems (Linux, macOS, Git Bash)

1.  **Make the Script Executable**:
    Open a terminal and run the following command to give the script execution permissions:
    ```bash
    chmod +x d:/MyLab/Python/Learning Exercise/melorinamail/melorinamail
    ```

2.  **Add to PATH**:
    To run `melorinamail` from anywhere, add its directory to your system's PATH. Open your shell's configuration file (e.g., `~/.bashrc`, `~/.zshrc`) and add the following line:
    ```bash
    export PATH="$PATH:d:/MyLab/Python/Learning Exercise/melorinamail"
    ```
    Save the file and restart your terminal or run `source ~/.bashrc` (or the relevant file) to apply the changes.

## Email Tracking
The tool now supports email open tracking using a hidden 1x1 pixel.

### How it Works
1.  **Tracking Server**: Run `python src/trackmail.py` to start the tracking server.
2.  **Unique ID**: Each recipient can be assigned a unique ID (e.g., `client_001`).
3.  **Tracking Pixel**: The tool injects a hidden image into your HTML emails pointing to `https://your-public-domain.com/t/{user_id}.gif`.
4.  **Logging**: When the email is opened, the server logs the timestamp, IP address, and User-Agent to `tracking_log.txt`.

### trackable.html
The [trackable.html](file:///d%3A/MyLab/Python/Learning%20Exercise/melorinamail/trackable.html) template includes a placeholder for the tracking URL.

To use it with the tracking server:
```bash
# Start the tracking server
python src/trackmail.py
```

*Note: For public tracking, you will need to host the server on a public domain or use a tool like ngrok to expose your local port.*

### config.json
Create a `config.json` file with the following structure:
```json
{
    "SENDER_EMAIL": "your-email@gmail.com",
    "APP_PASSWORD": "your-app-password",
    "SMTP_SERVER": "smtp.gmail.com",
    "SMTP_PORT": 587,
    "DEFAULT_TXT_FILE": "message.txt",
    "DEFAULT_HTML_FILE": "message.html",
    "DEFAULT_EMAILS_FILE": "emails.txt"
}
```
- `SENDER_EMAIL`: Your Gmail address.
- `APP_PASSWORD`: Your Gmail App Password (NOT your regular password).
- `SMTP_SERVER`: Default is `smtp.gmail.com`.
- `SMTP_PORT`: Default is `587`.
- `DEFAULT_TXT_FILE`: Path to your plain text message file.
- `DEFAULT_HTML_FILE`: Path to your HTML message file.
- `DEFAULT_EMAILS_FILE`: Path to your recipient list file.

*Note: If `config.json` is missing, the tool will fall back to default values.*
