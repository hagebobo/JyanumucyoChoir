# JYANUMUCYO Choir Website - Quick Reference Card

## 🔗 Important Links

### Website URLs
| Page | URL |
|------|-----|
| **Live Site** | https://jyanumucyo-choir.vercel.app |
| **GitHub Repo** | https://github.com/hagebobo/JyanumucyoChoir |
| **Admin Panel** | https://jyanumucyo-choir.vercel.app/admin.html |
| **Contact Form** | https://jyanumucyo-choir.vercel.app/contact.html |
| **Join Form** | https://jyanumucyo-choir.vercel.app/join.html |

### Database (Supabase)
| Resource | URL |
|----------|-----|
| **Dashboard** | https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz |
| **SQL Editor** | https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz/sql/new |
| **Applications Table** | https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz/editor/42005 |
| **Messages Table** | https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz/editor/42010 |
| **Settings Table** | https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz/editor/42015 |

---

## 🔑 Credentials

### Admin Panel
- **URL**: https://jyanumucyo-choir.vercel.app/admin.html
- **Password**: `Jyanu2025!`

### Supabase API
- **URL**: `https://glaknamdycwwufwhbbpz.supabase.co`
- **Anon Key**: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`
- **Project ID**: `glaknamdycwwufwhbbpz`

---

## 📊 Database Tables

### 1. applications
Stores singer applications from Join Us form
- **Status values**: pending, reviewed, accepted, rejected
- **Key fields**: full_name, email, phone, voice_part, status

### 2. contact_messages
Stores contact form submissions
- **Status values**: unread, read, replied, archived
- **Key fields**: full_name, email, subject, message, status

### 3. site_settings
Configuration settings
- **Key**: applications_open
- **Values**: 'true' or 'false'

---

## 🎯 Common Tasks

### View Applications in Admin Panel
1. Go to: https://jyanumucyo-choir.vercel.app/admin.html
2. Enter password: `Jyanu2025!`
3. Click "📝 Applications" tab
4. View, filter, and update statuses

### View Contact Messages
1. Same admin login
2. Click "💬 Contact Messages" tab
3. Review and respond to messages

### Turn Applications On/Off
1. Admin panel → Applications tab
2. Click the toggle button (green/red)
3. Changes take effect immediately

### Send Pre-filled Contact Form
```
https://jyanumucyo-choir.vercel.app/contact.html?name=NAME&email=EMAIL&subject=SUBJECT&message=MESSAGE&submit=true
```

---

## 🛠️ Local Development

### Start Local Server
```powershell
cd "e:\Bobo Datas\Ange wedding and JYANUMUCYO  Songs\site_updated"
python -m http.server 8000
```
Then access: http://localhost:8000

### Test Database Connection
Open: http://localhost:8000/test-supabase.html

### Push to GitHub
```bash
git add .
git commit -m "Your message"
git push origin main
```

---

## 📁 Important Files

| File | Purpose |
|------|---------|
| `DATABASE_CONFIG.md` | Complete database documentation |
| `ADMIN_GUIDE.md` | Admin panel usage guide |
| `SUPABASE_SETUP.md` | Database setup instructions |
| `URL_PARAMETERS_GUIDE.md` | Contact form URL parameters |
| `admin.html` | Admin panel (applications + messages) |
| `contact.html` | Contact form |
| `join.html` | Join Us / Singer application form |
| `test-supabase.html` | Database connection tester |

---

## 🆘 Troubleshooting

### "Failed to fetch" Error
1. Check internet connection
2. Verify tables exist in Supabase
3. Use test-supabase.html to diagnose
4. Ensure using web server (not file://)

### Admin Panel Not Loading Data
1. Verify password is correct
2. Check browser console (F12) for errors
3. Test connection with test-supabase.html
4. Verify Supabase URL and key

### Form Not Submitting
1. Check all required fields are filled
2. Open browser console (F12) for errors
3. Verify table exists in Supabase
4. Check RLS policies are set

---

## 📞 Contact Information

**Email**: jyanumucyochoir@gmail.com  
**Phone (President)**: +250 788 639 981  
**Phone (Secretary)**: +250 788 847 851  
**Location**: EAR St Paul Cathedral, Butare, Rwanda  

---

## 📚 Documentation Index

1. **DATABASE_CONFIG.md** - Database credentials & schema
2. **ADMIN_GUIDE.md** - How to use admin panel
3. **SUPABASE_SETUP.md** - Setup instructions
4. **URL_PARAMETERS_GUIDE.md** - Contact form parameters
5. **QUICK_REFERENCE.md** - This file (quick reference)

---

**Last Updated**: January 2026  
**Version**: 1.0  
**Website**: https://jyanumucyo-choir.vercel.app
