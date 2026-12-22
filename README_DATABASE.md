# 📚 Database Documentation Index

This folder contains comprehensive documentation for the JYANUMUCYO Choir website database.

## 📋 Documentation Files

### 1. **QUICK_REFERENCE.md** ⭐ START HERE
**Quick reference card with all essential information**
- Important URLs and links
- Credentials and passwords
- Common tasks
- Quick troubleshooting
- Perfect for: Daily use, quick lookups

### 2. **DATABASE_CONFIG.md** 🗄️ COMPLETE DATABASE INFO
**Complete database configuration and schema**
- Supabase project details
- API credentials
- Table schemas with all columns
- SQL scripts for setup
- Backup procedures
- Useful queries
- Perfect for: Setup, maintenance, development

### 3. **ADMIN_GUIDE.md** 👨‍💼 ADMIN PANEL GUIDE
**How to use the admin panel**
- Applications management
- Contact messages review
- Status management workflows
- Security best practices
- Perfect for: Admin users, choir leadership

### 4. **SUPABASE_SETUP.md** 🔧 SETUP INSTRUCTIONS
**Initial database setup guide**
- Step-by-step setup
- SQL scripts
- RLS policies
- Troubleshooting
- Perfect for: First-time setup, reinstallation

### 5. **URL_PARAMETERS_GUIDE.md** 🔗 URL PARAMETERS
**Contact form URL parameters**
- Pre-fill form fields via URL
- Auto-submit functionality
- URL encoding guide
- Use cases and examples
- Perfect for: Marketing, QR codes, integrations

### 6. **.env.example** ⚙️ ENVIRONMENT TEMPLATE
**Environment variables template**
- Copy to `.env` for local development
- Contains all configuration values
- Perfect for: Developers, local testing

---

## 🗂️ Database Structure Overview

```
JYANUMUCYO Database (Supabase PostgreSQL)
├── applications           (Singer applications from Join Us form)
│   ├── id (PK)
│   ├── full_name
│   ├── email
│   ├── phone
│   ├── age
│   ├── voice_part        (soprano/alto/tenor/bass)
│   ├── experience
│   ├── motivation
│   ├── status           (pending/reviewed/accepted/rejected)
│   └── created_at
│
├── contact_messages      (Contact form submissions)
│   ├── id (PK)
│   ├── full_name
│   ├── email
│   ├── phone
│   ├── subject
│   ├── message
│   ├── status           (unread/read/replied/archived)
│   └── created_at
│
└── site_settings         (Configuration)
    ├── key (PK)          (applications_open)
    ├── value            (true/false)
    └── updated_at
```

---

## 🚀 Quick Start

### For First-Time Setup:
1. Read **SUPABASE_SETUP.md**
2. Run SQL scripts in Supabase dashboard
3. Test with test-supabase.html
4. Access admin panel

### For Daily Use:
1. Keep **QUICK_REFERENCE.md** handy
2. Bookmark admin panel URL
3. Check **ADMIN_GUIDE.md** for workflows

### For Development:
1. Copy **.env.example** to `.env`
2. Read **DATABASE_CONFIG.md** for schema
3. Use test-supabase.html for testing

### For Marketing/Integration:
1. Read **URL_PARAMETERS_GUIDE.md**
2. Create pre-filled contact form links
3. Generate QR codes

---

## 🔗 Key URLs

| Resource | URL |
|----------|-----|
| **Live Website** | https://jyanumucyo-choir.vercel.app |
| **Admin Panel** | https://jyanumucyo-choir.vercel.app/admin.html |
| **Supabase Dashboard** | https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz |
| **GitHub Repo** | https://github.com/hagebobo/JyanumucyoChoir |

---

## 🔐 Security Notes

✅ **Safe to share publicly:**
- Supabase URL
- Supabase Anonymous (anon) Key
- Database structure/schema
- Documentation files

❌ **Never share publicly:**
- Admin panel password
- Supabase Service Role Key (if you have one)
- Personal user data from database

---

## 📞 Support

**Technical Issues:**
- Check QUICK_REFERENCE.md
- Use test-supabase.html to diagnose
- Review DATABASE_CONFIG.md

**General Questions:**
- Email: jyanumucyochoir@gmail.com
- Phone: +250 788 639 981 (President)
- Phone: +250 788 847 851 (Secretary)

---

## 📊 Database Access Methods

### 1. Admin Panel (Recommended for most users)
- **URL**: https://jyanumucyo-choir.vercel.app/admin.html
- **Features**: View, filter, update statuses
- **Perfect for**: Non-technical users, daily management

### 2. Supabase Dashboard (For advanced users)
- **URL**: https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz
- **Features**: Direct SQL, table editor, backups
- **Perfect for**: Technical users, bulk operations

### 3. API Access (For developers)
- **Base URL**: https://glaknamdycwwufwhbbpz.supabase.co/rest/v1/
- **Features**: Programmatic access, integrations
- **Perfect for**: Custom integrations, automation

---

## 🛠️ Maintenance Tasks

### Daily:
- Review new applications/messages in admin panel
- Respond to urgent messages
- Update statuses

### Weekly:
- Archive old messages
- Review accepted applications
- Check database usage in Supabase

### Monthly:
- Create database backup
- Review access logs
- Update documentation if needed

---

## 📈 Database Statistics

**Current Tables**: 3  
**Total Records**: Variable (check admin panel)  
**Storage Used**: Check Supabase dashboard  
**Last Updated**: January 2026  

---

## 🔄 Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Jan 2026 | Initial database setup |
| 1.1 | Jan 2026 | Added contact_messages table |
| 1.2 | Jan 2026 | Added URL parameters support |

---

**Website**: https://jyanumucyo-choir.vercel.app  
**Location**: EAR Diocese Butare, Rwanda  
**Maintained by**: JYANUMUCYO Choir IT Team
