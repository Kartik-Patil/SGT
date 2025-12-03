# EmailJS Setup Guide for Contact Form

The contact form is now configured to send emails directly to **sgt.tech.info@gmail.com** using EmailJS. Follow these steps to complete the setup:

## Step 1: Create EmailJS Account

1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Click "Sign Up" and create a free account
3. Verify your email address

## Step 2: Add Email Service

1. In EmailJS dashboard, go to **Email Services**
2. Click **Add New Service**
3. Choose **Gmail** as the service
4. Connect your Gmail account (sgt.tech.info@gmail.com)
5. Copy the **Service ID** (looks like: `service_xxxxxxx`)

## Step 3: Create Email Template

1. Go to **Email Templates** in the dashboard
2. Click **Create New Template**
3. Use this template structure:

```
Subject: New Contact Form Submission from {{from_name}}

From: {{from_name}}
Email: {{from_email}}

Message:
{{message}}
```

4. Save the template and copy the **Template ID** (looks like: `template_xxxxxxx`)

## Step 4: Get Public Key

1. Go to **Account** → **General**
2. Find your **Public Key** (looks like a random string)
3. Copy this key

## Step 5: Update the Code

Open `src/components/Contact.jsx` and replace these values (around line 26-28):

```javascript
const serviceId = 'service_xxxxxxx'; // Replace with your Service ID
const templateId = 'template_xxxxxxx'; // Replace with your Template ID
const publicKey = 'YOUR_PUBLIC_KEY'; // Replace with your Public Key
```

## Step 6: Test the Form

1. Start your development server: `npm run dev`
2. Go to the Contact section
3. Fill out the form and submit
4. Check sgt.tech.info@gmail.com inbox for the test email

## Features Implemented

✅ Direct email sending without opening email client
✅ Loading state while sending
✅ Success/error notifications
✅ Form clears after successful submission
✅ Professional email format
✅ All emails go to: sgt.tech.info@gmail.com

## Free Tier Limits

EmailJS free tier includes:
- 200 emails per month
- All features included
- No credit card required

For more emails, you can upgrade to a paid plan later.

## Troubleshooting

If emails aren't sending:
1. Check browser console for errors
2. Verify all IDs and keys are correct
3. Make sure Gmail service is properly connected in EmailJS
4. Check spam folder for test emails
5. Ensure you're not exceeding the monthly limit
