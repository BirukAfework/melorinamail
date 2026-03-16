# LOG - Bulk Email Sender Project

## Prompt: 2026-03-16 (Update 3)
Add tracking functionality with `trackmail.py` and `trackable.html`.
 import os 
 import sys 
 import getpass 
 import time 
 import re 
 from email.mime.text import MIMEText 
 from email.mime.multipart import MIMEMultipart 
 from typing import List, Tuple 
 
 
 # === CONFIGURATION === 
 SENDER_EMAIL = "bkmen2580@gmail.com" 
 APP_PASSWORD = "knme uurw zvad efqc" 
 SMTP_SERVER = "smtp.gmail.com" 
 SMTP_PORT = 587 
 DEFAULT_TXT_FILE = "message.txt" 
 DEFAULT_HTML_FILE = "message.html" 
 DEFAULT_EMAILS_FILE = "emails.txt" 
 
 
 def validate_email(email: str) -> bool: 
     """Check if the email format is valid.""" 
     pattern = r'^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$' 
     return re.match(pattern, email) is not None 
 
 
 def send_email(to_email: str, subject: str, body: str, is_html: bool = False) -> Tuple[bool, str]: 
     """Sends an email using the pre-configured credentials.""" 
     if not validate_email(to_email): 
         return False, f"Invalid email address format: {to_email}" 
 
 
     try: 
         msg = MIMEMultipart() 
         msg['From'] = SENDER_EMAIL 
         msg['To'] = to_email 
         msg['Subject'] = subject 
         
         # Determine MIME type 
         mime_type = 'html' if is_html else 'plain' 
         msg.attach(MIMEText(body, mime_type)) 
 
 
         # Secure SMTP Connection 
         with smtplib.SMTP(SMTP_SERVER, SMTP_PORT) as server: 
             server.starttls()  # Upgrade to TLS 
             server.login(SENDER_EMAIL, APP_PASSWORD) 
             server.send_message(msg) 
             
         return True, f"Successfully sent to {to_email}" 
     except Exception as e: 
         return False, f"Failed to send to {to_email}: {str(e)}" 
 
 
 def load_message_from_file(file_path: str) -> Tuple[str, str, bool]: 
     """Reads the subject (first line) and body (rest) from a file. Returns (subject, body, is_html).""" 
     if not os.path.exists(file_path): 
         raise FileNotFoundError(f"Message file '{file_path}' not found.") 
         
     is_html = file_path.lower().endswith('.html') 
     
     with open(file_path, 'r', encoding='utf-8') as f: 
         lines = f.readlines() 
         if not lines: 
             raise ValueError(f"Message file '{file_path}' is empty.") 
             
         subject = lines[0].strip() 
         body = "".join(lines[1:]).strip() 
         return subject, body, is_html 
 
 
 def run_interactive(): 
     print("="*40) 
     print("   PYTHON BULK EMAIL SENDER (v2.1)   ") 
     print("="*40) 
     
     # 1. Selection Mode 
     print("\n[STEP 1] Select Sending Mode:") 
     print("   1. Single Outgoing Email") 
     print("   2. Batch Process (Bulk from file)") 
     choice = input("\nEnter Choice (1/2): ").strip() 
 
 
     # 2. Destination Input 
     recipients: List[str] = [] 
     if choice == '1': 
         print("\n[STEP 2] Enter Recipient Address:") 
         target = input("   > Email: ").strip() 
         if not target: 
             print("Error: Recipient email cannot be empty.") 
             return 
         recipients = [target] 
     elif choice == '2': 
         print("\n[STEP 2] Enter List File Path (Default: emails.txt):") 
         path = input("   > Path: ").strip() or DEFAULT_EMAILS_FILE 
         if not os.path.exists(path): 
             print(f"Error: List file '{path}' not found.") 
             return 
         with open(path, 'r') as f: 
             recipients = [line.strip() for line in f if line.strip()] 
         print(f"Loaded {len(recipients)} recipients.") 
     else: 
         print("Invalid choice. Exiting.") 
         return 
 
 
     # 3. Content Selection 
     print("\n[STEP 3] Email Content Source:") 
     print("   1. Use 'message.txt' (Plain Text)") 
     print("   2. Use 'message.html' (Rich HTML)") 
     print("   3. Manual Entry") 
     content_choice = input("\nEnter Choice (1/2/3): ").strip() 
 
 
     subject, body = "", "" 
     is_html = False 
     
     if content_choice == '1': 
         try: 
             subject, body, is_html = load_message_from_file(DEFAULT_TXT_FILE) 
             print(f"   Subject Loaded: {subject}") 
         except Exception as e: 
             print(f"Error: {e}") 
             return 
     elif content_choice == '2': 
         try: 
             subject, body, is_html = load_message_from_file(DEFAULT_HTML_FILE) 
             print(f"   Subject Loaded: {subject}") 
         except Exception as e: 
             print(f"Error: {e}") 
             return 
     else: 
         subject = input("   Enter Subject: ").strip() 
         print("   Enter Body (type 'END' on a new line to finish):") 
         body_lines = [] 
         while True: 
             line = input("   | ") 
             if line == 'END': 
                 break 
             body_lines.append(line) 
         body = "\n".join(body_lines) 
         is_html = False 
 
 
     # 4. Review and Send 
     print("\n" + "="*40) 
     print(f"SUMMARY:") 
     print(f"  Total Recipients: {len(recipients)}") 
     print(f"  Subject: {subject}") 
     print(f"  Format: {'HTML' if is_html else 'Plain Text'}") 
     print("="*40) 
     
     confirm = input("\nProceed with sending? (y/n): ").strip().lower() 
     if confirm != 'y': 
         print("Operation cancelled.") 
         return 
 
 
     print("\nLaunching Transmission...") 
     for i, recipient in enumerate(recipients, 1): 
         success, response = send_email(recipient, subject, body, is_html) 
         
         if success: 
             print(f"  ✅ {recipient} Success") 
         else: 
             print(f"  ❌ {recipient} Failed: {response}") 
         
         # Security/Rate Limiting for Bulk 
         if choice == '2' and i < len(recipients): 
             time.sleep(1) # Wait 1 second between batch sends 
 
 
     print("\nTask Completed Successfully.") 
 
 
 if __name__ == "__main__": 
     try: 
         run_interactive() 
     except KeyboardInterrupt: 
         print("\n\nOperation cancelled. Exiting.") 
         sys.exit(0) 
     except Exception as e: 
         print(f"\nCritical Error: {e}")
