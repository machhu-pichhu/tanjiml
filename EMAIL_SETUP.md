# Email Setup Instructions

Your contact form is now ready to send emails directly to your inbox! Here's how to complete the setup:

## Option 1: Resend (Recommended - Free tier available)

1. **Sign up for Resend**: Go to [resend.com](https://resend.com) and create a free account
2. **Verify your domain** (or use Resend's test domain for development):
   - Add your domain in the Resend dashboard
   - Follow DNS verification steps
   - Or use their onboarding domain for testing: `onboarding@resend.dev`
3. **Get your API key**:
   - Go to API Keys section in Resend dashboard
   - Create a new API key
   - Copy the key (starts with `re_`)
4. **Update environment variable**:
   - Replace the placeholder API key with your real key
   - In production, set `RESEND_API_KEY` to your real key

## Option 2: Alternative Email Services

If you prefer other services, the code can be easily adapted for:

### Gmail SMTP

- Use app passwords (not your regular password)
- Requires 2FA enabled on your Google account

### SendGrid

- Free tier available
- Replace Resend code with SendGrid SDK

### AWS SES

- Very reliable and cheap
- Requires AWS account setup

## Current Setup

✅ Contact form is implemented and ready
✅ Email template with professional styling
✅ Form validation and error handling
✅ Responsive design
✅ Reply-to functionality (you can reply directly to sender)

## Email Features

- **Professional HTML formatting** with styled tables and buttons
- **Plain text fallback** for compatibility
- **Direct reply button** to easily respond to inquiries
- **Complete form data** including timestamp
- **Anti-spam validation** with email format checking
- **Error handling** with user-friendly messages

## Testing

1. Replace the placeholder API key with a real one
2. Update the "from" email in `server/routes/contact.ts` (line 65) to match your verified domain
3. Fill out your contact form
4. Check your inbox at `tanjimazad.me@gmail.com`

## Development vs Production

- **Development**: Use Resend's test domain or your verified domain
- **Production**: Ensure your domain is verified and API key is properly secured

Your contact form will now send beautiful, professional emails directly to your inbox whenever someone reaches out through your portfolio!
