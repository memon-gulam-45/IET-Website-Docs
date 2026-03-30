# IET – Ittefaq Education Trust Website

A dynamic and fully manageable website built for **Ittefaq Education Trust** to showcase its institutes, staff, achievements, activities, and academic results.
The platform follows a **Content Management System (CMS) approach**, allowing administrators to easily update content without modifying code.

The website is built using **Node.js, Express, EJS, Tailwind CSS, and MongoDB**, following the **MVC architecture pattern** for scalability and maintainability.

---

# 🌐 Live Deployment

The project is deployed on **Render**. <br>
🔗 [https://iet-website.onrender.com/](https://iet-website.onrender.com/)

---

# 🚀 Tech Stack

### Backend

* Node.js
* Express.js
* REST API
* MongoDB Atlas
* Mongoose

### Frontend

* EJS (Embedded JavaScript Templates)
* Tailwind CSS
* GLightbox (Image lightbox gallery)

### Authentication & Security

* Passport.js (Admin Authentication)

### File & Media Management

* Multer (File uploads)
* Cloudinary (Image storage & optimization)

### Deployment

* Render
* MongoDB Atlas

### Architecture

* MVC (Model – View – Controller)

---

# 📌 Website Pages / Sections

## Navbar

A persistent navigation header providing quick access to all major pages.

## Home

Landing page featuring:

* Hero banner
* Trust name and tagline
* Call-to-action button
* Campus image

## About

Contains the core philosophy of the trust:

* Vision
* Mission
* Values

## Institutes

Displays educational institutes under the trust with title and description.

Admin Capabilities:

* Add institute
* Edit institute
* Delete institute

## Staff Members

Directory of faculty and staff members including:

* Profile photo
* Name
* Designation
* Department

Admin Capabilities:

* Add staff member
* Edit profile
* Delete profile

## Results

Shows student results and academic toppers.

Admin Capabilities:

* Add result
* Edit result
* Delete result

## Achievements

Highlights awards and milestones achieved by students or the trust.

Admin Capabilities:

* Add achievements
* Edit achievements
* Delete achievements

## Activities

Displays extracurricular activities such as sports, arts, and events.

Features:

* Uses **GLightbox** for responsive image popups

Admin Capabilities:

* Add activities
* Edit activities
* Delete activities

## National Festivals

Celebrates cultural and patriotic events such as:

* Independence Day
* Republic Day

Features:

* GLightbox image gallery

Admin Capabilities:

* Add festivals
* Edit festivals
* Delete festivals

## Gallery

Central image gallery showcasing:

* Campus life
* Events
* Student activities

Features:

* Grid layout
* GLightbox slideshow

Admin Capabilities:

* Add images
* Edit images
* Delete images

## Contact

Displays contact information including:

* Address
* Phone numbers
* Email
* Office information

## Footer

Includes:

* Trust logo/name
* Short description
* Quick links
* Copyright information

---

# 🔐 Admin Functionality

The website includes an **admin dashboard** secured with **Passport.js authentication**.

Admin can:

* Manage all website content
* Upload images using Multer
* Store images on Cloudinary
* Add / Edit / Delete entries dynamically

Editable Sections:

* Home
* About
* Institutes
* Staff Members
* Results
* Achievements
* Activities
* National Festivals
* Gallery
* Contact

Static Elements:

* Navbar
* Footer

---

# 📂 Project Folder Structure

<pre>
Ittefaqe Edu
│
├── models
│   ├── About.js
│   ├── Achieve.js
│   ├── Activity.js
│   ├── Contact.js
│   ├── Festival.js
│   ├── Gallery.js
│   ├── Home.js
│   ├── Institute.js
│   ├── InstitutePage.js
│   ├── Result.js
│   ├── Staff.js
│   └── User.js
│
├── public
│   ├── css
│   │   └── style.css
│   ├── images
│   │   └── hero.png
│   └── js
│       └── navbar.js
│
├── routes
│   ├── admin.routes.js
│   └── public.routes.js
│
├── views
│   │
│   ├── admin
│   │   ├── boilerplate.ejs
│   │   ├── edit-about.ejs
│   │   ├── edit-achieve.ejs
│   │   ├── edit-activity.ejs
│   │   ├── edit-contact.ejs
│   │   ├── edit-festival.ejs
│   │   ├── edit-gallery.ejs
│   │   ├── edit-home.ejs
│   │   ├── edit-institute.ejs
│   │   ├── edit-result.ejs
│   │   ├── edit-staff.ejs
│   │   └── login.ejs
│   │
│   ├── layouts
│   │   └── main.ejs
│   │
│   ├── pages
│   │   ├── about.ejs
│   │   ├── achieve.ejs
│   │   ├── activity.ejs
│   │   ├── contact.ejs
│   │   ├── festival.ejs
│   │   ├── gallery.ejs
│   │   ├── home.ejs
│   │   ├── institute.ejs
│   │   ├── result.ejs
│   │   └── staff.ejs
│   │
│   └── partials
│       ├── flash.ejs
│       ├── footer.ejs
│       └── navbar.ejs
│
├── .gitignore
├── app.js
├── cloudConfig.js
├── package-lock.json
└── package.json
</pre>

---

# 📸 Features

✔ Dynamic CMS-based content management <br>
✔ Admin authentication system <br>
✔ Image upload with Cloudinary <br>
✔ Responsive UI with Tailwind CSS <br>
✔ Interactive image gallery using GLightbox <br>
✔ Clean MVC architecture <br>
✔ MongoDB Atlas cloud database <br>
✔ Render deployment support <br>

---

## ⚠️ Important Note

> 🚨 This repository is **documentation-only**.  
> The actual source code is maintained in a **private repository**.

If you are:
- 💼 Recruiter / HR  
- 🤝 Contributor  
- 👨‍💻 Developer interested in collaboration  

📩 Feel free to contact: **memongulam45@gmail.com**

---

# 👤 Author

**Gulam Mohyudin Memon** <br>
 _Full Stack Web Developer_

> Designed and developed the Ittefaq Education Trust (IET) Website with a focus on clean structure, easy content management, and a smooth user experience. The platform enables administrators to efficiently manage institutes, staff members, results, achievements, activities, festivals, and gallery content through a dynamic CMS-based system.
---

# 📜 License

This project is created for **Ittefaq Education Trust** and is intended for educational and institutional use.
