# Contact Form URL Parameters Guide

## 🎯 Overview

The contact form now supports pre-filling fields via URL parameters, making it easy to create direct links for specific purposes.

## 📋 Available Parameters

| Parameter | Required | Description | Example |
|-----------|----------|-------------|---------|
| `name` | No | Sender's full name | `name=John Doe` |
| `email` | No | Sender's email | `email=john@example.com` |
| `phone` | No | Phone number | `phone=0788861369` |
| `subject` | No | Message subject | `subject=Appreciation` |
| `message` | No | Message content | `message=Thank you!` |
| `submit` | No | Auto-submit form | `submit=true` |

## 🔗 How to Use

### Method 1: Pre-fill Only (User Clicks Submit)

This fills the form but requires the user to click "Send Message":

```
https://jyanumucyo-choir.vercel.app/contact.html?name=Bobo&email=hagebobo@gmail.com&phone=0788861369&subject=Appreciation&message=You+sing+well
```

**What happens:**
1. Form opens with fields pre-filled
2. User can review/edit the message
3. User clicks "Send Message" button
4. Message is saved to database

### Method 2: Auto-Submit (Automatic Sending)

This fills AND automatically submits the form:

```
https://jyanumucyo-choir.vercel.app/contact.html?name=Bobo&email=hagebobo@gmail.com&phone=0788861369&subject=Appreciation&message=You+sing+well&submit=true
```

**What happens:**
1. Form opens with fields pre-filled
2. After 0.5 seconds, form automatically submits
3. Success message appears
4. URL parameters are cleared
5. Form resets

## 📝 Examples

### Example 1: Appreciation Message
```
https://jyanumucyo-choir.vercel.app/contact.html?name=Maria&email=maria@example.com&subject=Thank You&message=Your concert was amazing!&submit=true
```

### Example 2: Inquiry
```
https://jyanumucyo-choir.vercel.app/contact.html?name=Peter&email=peter@example.com&phone=0781234567&subject=Performance Request&message=We would like to invite you to perform at our event
```

### Example 3: Feedback
```
https://jyanumucyo-choir.vercel.app/contact.html?subject=Website Feedback&message=The website looks great!
```

## 🔧 URL Encoding

Special characters need to be URL-encoded:

| Character | Encoded | Use |
|-----------|---------|-----|
| Space | `+` or `%20` | Words separation |
| New line | `%0D%0A` | Line breaks |
| `&` | `%26` | Ampersand |
| `?` | `%3F` | Question mark |
| `=` | `%3D` | Equals sign |
| `#` | `%23` | Hash/pound |
| `@` | `%40` | At symbol |

**Example with line breaks:**
```
message=Line 1%0D%0A%0D%0ALine 2%0D%0A%0D%0AGod bless you!
```

Becomes:
```
Line 1

Line 2

God bless you!
```

## 🛠️ Testing

**Test on localhost:**
```
http://localhost:8000/contact.html?name=Test&email=test@example.com&subject=Test&message=Testing&submit=true
```

**Test on live site:**
```
https://jyanumucyo-choir.vercel.app/contact.html?name=Test&email=test@example.com&subject=Test&message=Testing&submit=true
```

## ⚠️ Important Notes

1. **Auto-submit requires all required fields:**
   - `name`
   - `email`
   - `subject`
   - `message`
   
   If any are missing, the form will just pre-fill but NOT auto-submit.

2. **User can still see the form:**
   Even with `submit=true`, the user will see the form for 0.5 seconds before it auto-submits.

3. **Success/error messages:**
   - Success: Green message appears at top of form
   - Error: Red message appears with error details

4. **Database required:**
   The contact_messages table must exist in Supabase for messages to be saved.

## 🎯 Use Cases

### 1. QR Code for Events
Create a QR code linking to:
```
https://jyanumucyo-choir.vercel.app/contact.html?subject=Event Inquiry
```

### 2. Email Campaigns
Add pre-filled feedback links in newsletters:
```
https://jyanumucyo-choir.vercel.app/contact.html?subject=Newsletter Feedback&message=I enjoyed this month's newsletter
```

### 3. Social Media
Share appreciation links on Facebook/Twitter:
```
https://jyanumucyo-choir.vercel.app/contact.html?subject=Appreciation&message=Thank you for the beautiful music!
```

### 4. Automated Systems
Have other systems send messages automatically:
```
https://jyanumucyo-choir.vercel.app/contact.html?name=System&email=system@example.com&subject=Automated Report&message=Monthly report&submit=true
```

## 🔍 Debugging

If messages aren't appearing in the admin panel:

1. **Check the browser console (F12)** for errors
2. **Verify the URL is correct** (especially encoding)
3. **Check Supabase dashboard** to see if the table exists
4. **Use test-supabase.html** to verify connection
5. **Check required fields** are all present for auto-submit

## 📧 Support

If you encounter issues:
- Check SUPABASE_SETUP.md
- Use test-supabase.html to diagnose
- Email: jyanumucyochoir@gmail.com

---

**Pro Tip**: You can use online URL encoders to properly encode your message text before creating links!
