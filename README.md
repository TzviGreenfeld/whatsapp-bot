# WhatsApp Forwarder

A Node.js application that automatically forwards messages from one WhatsApp chat to another. This bot uses the WhatsApp Web API through the `whatsapp-web.js` library and includes optional email notifications for QR code authentication.

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- A WhatsApp account
- (Optional) Resend API account for email notifications

## Installation

1. Clone this repository:
```bash
git clone https://github.com/TzviGreenfeld/whatsapp-forwarder.git
cd whatsapp-forwarder
```

2. Install dependencies:
```bash
npm install
```

3. Copy the environment template and configure your settings:
```bash
cp .env.template .env
```

4. Edit the `.env` file with your configuration (see Configuration section below).

## Configuration

Edit the `.env` file with your specific settings:

### Required Settings

```env
# Source chat (where messages are forwarded FROM)
SOURCE_CHAT_NAME=Your Source Chat Name
SOURCE_CHAT_ID=120363418671163983@g.us

# Destination chat (where messages are forwarded TO)  
DESTINATION_CHAT_NAME=Your Destination Chat Name
DESTINATION_CHAT_ID=120363404694210667@g.us
```

### Optional Settings

```env
# Email Configuration (optional - for QR code delivery)
RESEND_API_KEY=your-resend-api-key
EMAIL_FROM=your-email@yourdomain.com
QR_EMAIL_TO=your-email@example.com

# Debug mode
DEBUG=true
```

### Getting Chat IDs

To find your chat IDs:

1. Run the application with `DEBUG=true`
2. After authentication, the console will display all available chats with their IDs
3. Copy the desired chat IDs to your `.env` file

Alternatively, you can use just the chat names if they're unique and in English.

## Usage

1. Start the application:
```bash
node whatsapp-forwarder.js
```

2. On first run, scan the QR code with your WhatsApp mobile app:
   - The QR code will be displayed in the terminal
   - If email is configured, the QR code will also be sent to your email

3. Once authenticated, the bot will start forwarding messages from the source chat to the destination chat.

## Email Configuration (Optional)

The Resend API key is **optional**. If you don't want email notifications for QR codes, simply leave the email-related environment variables empty or remove them from your `.env` file.

To set up email notifications:

1. Sign up for a [Resend](https://resend.com) account
2. Get your API key from the Resend dashboard
3. Configure your domain and verify it with Resend
4. Add the following to your `.env` file:
   ```env
   RESEND_API_KEY=your-resend-api-key
   EMAIL_FROM=your-verified-email@yourdomain.com
   QR_EMAIL_TO=recipient@example.com
   ```

## License

This project is open source and available under the [MIT License](LICENSE).

## Disclaimer

This project is not affiliated with WhatsApp Inc. Use at your own risk and ensure compliance with WhatsApp's Terms of Service.
