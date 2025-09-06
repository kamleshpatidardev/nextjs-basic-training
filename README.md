# Next.js 15 Hands-on Exercise - Step by Step Guide


## **STEP 1: Project Setup **

### **1.1 Create New Next.js Project**
```bash
# Open terminal and run:
npx create-next-app@latest company-website --typescript --tailwind --eslint --app

# Navigate to project:
cd company-website

# Start development server:
npm run dev
```

### **1.2 Open in Browser**
- Navigate to `http://localhost:3000`
- You should see the default Next.js welcome page

### **1.3 Open Project in Code Editor**
- Open the `company-website` folder in VS Code
- Explore the file structure (relate to Drupal's structure)

---

## **STEP 2: Clean Up & Create Basic Home Page **

### **2.1 Clean Up Default Content**
Replace content in `app/page.tsx`:

```tsx
export default function Home() {
  return (
    <main className="min-h-screen bg-gray-50">
      <div className="container mx-auto px-4 py-8">
        <header className="text-center mb-12">
          <h1 className="text-5xl font-bold text-gray-800 mb-4">
            TechCorp Solutions
          </h1>
          <p className="text-xl text-gray-600 max-w-2xl mx-auto">
            We build innovative web solutions that transform businesses 
            and create exceptional user experiences.
          </p>
        </header>

        <div className="grid md:grid-cols-3 gap-8 max-w-4xl mx-auto">
          <div className="bg-white p-6 rounded-lg shadow-md">
            <h3 className="text-xl font-semibold mb-3">Fast Development</h3>
            <p className="text-gray-600">
              Quick turnaround times with modern development practices.
            </p>
          </div>
          
          <div className="bg-white p-6 rounded-lg shadow-md">
            <h3 className="text-xl font-semibold mb-3">Scalable Solutions</h3>
            <p className="text-gray-600">
              Built to grow with your business needs and requirements.
            </p>
          </div>
          
          <div className="bg-white p-6 rounded-lg shadow-md">
            <h3 className="text-xl font-semibold mb-3">Expert Support</h3>
            <p className="text-gray-600">
              Ongoing maintenance and support from experienced developers.
            </p>
          </div>
        </div>
      </div>
    </main>
  )
}
```

### **2.2 Test Your Changes**
- Save the file
- Check browser - changes should appear automatically (hot reload)
- **Drupal Comparison**: No cache clearing needed!

---

## **STEP 3: Create Navigation Component **

### **3.1 Create Components Folder**
```bash
# In your project root, create:
mkdir components
```

### **3.2 Create Navigation Component**
Create `components/Navigation.tsx`:

```tsx
import Link from 'next/link'

export default function Navigation() {
  return (
    <nav className="bg-blue-600 shadow-lg">
      <div className="container mx-auto px-4">
        <div className="flex justify-between items-center py-4">
          <Link href="/" className="text-white text-2xl font-bold">
            TechCorp
          </Link>
          
          <ul className="flex space-x-6">
            <li>
              <Link 
                href="/" 
                className="text-white hover:text-blue-200 transition-colors"
              >
                Home
              </Link>
            </li>
            <li>
              <Link 
                href="/about" 
                className="text-white hover:text-blue-200 transition-colors"
              >
                About
              </Link>
            </li>
            <li>
              <Link 
                href="/services" 
                className="text-white hover:text-blue-200 transition-colors"
              >
                Services
              </Link>
            </li>
            <li>
              <Link 
                href="/contact" 
                className="text-white hover:text-blue-200 transition-colors"
              >
                Contact
              </Link>
            </li>
          </ul>
        </div>
      </div>
    </nav>
  )
}
```

### **3.3 Add Navigation to Layout**
Update `app/layout.tsx`:

```tsx
import type { Metadata } from 'next'
import { Inter } from 'next/font/google'
import './globals.css'
import Navigation from '@/components/Navigation'

const inter = Inter({ subsets: ['latin'] })

export const metadata: Metadata = {
  title: 'TechCorp Solutions',
  description: 'Innovative web solutions for modern businesses',
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body className={inter.className}>
        <Navigation />
        {children}
        <footer className="bg-gray-800 text-white py-8 mt-12">
          <div className="container mx-auto px-4 text-center">
            <p>&copy; 2024 TechCorp Solutions. All rights reserved.</p>
          </div>
        </footer>
      </body>
    </html>
  )
}
```

**Check Result**: Navigation should now appear on your home page

---

## **STEP 4: Create About Page **

### **4.1 Create About Page**
Create folder and file: `app/about/page.tsx`:

```tsx
export default function About() {
  return (
    <main className="min-h-screen bg-gray-50 py-8">
      <div className="container mx-auto px-4">
        <div className="max-w-4xl mx-auto">
          <h1 className="text-4xl font-bold text-center mb-8">About TechCorp</h1>
          
          <div className="bg-white rounded-lg shadow-md p-8 mb-8">
            <h2 className="text-2xl font-semibold mb-4">Our Story</h2>
            <p className="text-gray-600 mb-4">
              Founded in 2020, TechCorp Solutions emerged from a simple idea: 
              technology should empower businesses, not complicate them. Our team 
              of experienced developers, designers, and consultants work together 
              to create web solutions that are both powerful and user-friendly.
            </p>
            <p className="text-gray-600">
              We specialize in modern web technologies like Next.js, React, and 
              headless CMS solutions, helping businesses transition from traditional 
              platforms like Drupal to more flexible, performant architectures.
            </p>
          </div>

          <div className="grid md:grid-cols-2 gap-8">
            <div className="bg-white rounded-lg shadow-md p-6">
              <h3 className="text-xl font-semibold mb-3">Our Mission</h3>
              <p className="text-gray-600">
                To deliver cutting-edge web solutions that drive business growth 
                and provide exceptional user experiences.
              </p>
            </div>
            
            <div className="bg-white rounded-lg shadow-md p-6">
              <h3 className="text-xl font-semibold mb-3">Our Values</h3>
              <ul className="text-gray-600 space-y-2">
                <li>• Innovation in every project</li>
                <li>• Quality code and design</li>
                <li>• Transparent communication</li>
                <li>• Long-term partnerships</li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </main>
  )
}
```

### **4.2 Test Navigation**
- Click "About" in navigation
- URL should change to `/about`
- **Drupal Comparison**: No URL alias configuration needed!

---

## **STEP 5: Create Services Page with Dynamic Content **

### **5.1 Create Services Page**
Create `app/services/page.tsx`:

```tsx
// Simulate data (in real app, this would come from API/CMS)
const servicesData = [
  {
    id: 1,
    title: "Web Development",
    description: "Custom websites and web applications built with modern technologies",
    features: ["Responsive Design", "SEO Optimized", "Fast Loading"],
    price: "Starting at $2,500"
  },
  {
    id: 2,
    title: "CMS Migration",
    description: "Migrate from Drupal, WordPress, or other CMS to modern solutions",
    features: ["Data Preservation", "SEO Maintained", "Training Included"],
    price: "Starting at $5,000"
  },
  {
    id: 3,
    title: "Technical Consulting",
    description: "Expert guidance on architecture, performance, and best practices",
    features: ["Code Review", "Architecture Planning", "Team Training"],
    price: "Starting at $150/hour"
  },
  {
    id: 4,
    title: "Maintenance & Support",
    description: "Ongoing support, updates, and maintenance for your web applications",
    features: ["24/7 Monitoring", "Regular Updates", "Performance Optimization"],
    price: "Starting at $500/month"
  }
]

export default function Services() {
  return (
    <main className="min-h-screen bg-gray-50 py-8">
      <div className="container mx-auto px-4">
        <h1 className="text-4xl font-bold text-center mb-8">Our Services</h1>
        <p className="text-xl text-gray-600 text-center mb-12 max-w-3xl mx-auto">
          We offer comprehensive web development services to help your business 
          succeed in the digital landscape.
        </p>

        <div className="grid md:grid-cols-2 gap-8 max-w-6xl mx-auto">
          {servicesData.map((service) => (
            <ServiceCard key={service.id} service={service} />
          ))}
        </div>
      </div>
    </main>
  )
}

// Service Card Component
function ServiceCard({ service }: { service: typeof servicesData[0] }) {
  return (
    <div className="bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow">
      <h3 className="text-2xl font-semibold mb-3">{service.title}</h3>
      <p className="text-gray-600 mb-4">{service.description}</p>
      
      <div className="mb-4">
        <h4 className="font-semibold mb-2">Features:</h4>
        <ul className="text-gray-600 space-y-1">
          {service.features.map((feature, index) => (
            <li key={index}>• {feature}</li>
          ))}
        </ul>
      </div>
      
      <div className="border-t pt-4 flex justify-between items-center">
        <span className="text-lg font-semibold text-blue-600">
          {service.price}
        </span>
        <button className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 transition-colors">
          Learn More
        </button>
      </div>
    </div>
  )
}
```

**Key Learning Points:**
- **Component Reuse**: `ServiceCard` component is reused for each service
- **Props**: Data passed from parent to child component
- **Map Function**: Similar to Drupal's `foreach` in Twig templates

---

## **STEP 6: Create Contact Page **

### **6.1 Create Contact Page**
Create `app/contact/page.tsx`:

```tsx
export default function Contact() {
  return (
    <main className="min-h-screen bg-gray-50 py-8">
      <div className="container mx-auto px-4">
        <h1 className="text-4xl font-bold text-center mb-8">Contact Us</h1>
        
        <div className="max-w-4xl mx-auto grid md:grid-cols-2 gap-8">
          {/* Contact Information */}
          <div className="bg-white rounded-lg shadow-md p-6">
            <h2 className="text-2xl font-semibold mb-6">Get in Touch</h2>
            
            <div className="space-y-4">
              <div>
                <h3 className="font-semibold text-gray-800">Address</h3>
                <p className="text-gray-600">
                  123 Tech Street<br />
                  San Francisco, CA 94105
                </p>
              </div>
              
              <div>
                <h3 className="font-semibold text-gray-800">Phone</h3>
                <p className="text-gray-600">(555) 123-4567</p>
              </div>
              
              <div>
                <h3 className="font-semibold text-gray-800">Email</h3>
                <p className="text-gray-600">hello@techcorp.com</p>
              </div>
              
              <div>
                <h3 className="font-semibold text-gray-800">Business Hours</h3>
                <p className="text-gray-600">
                  Monday - Friday: 9:00 AM - 6:00 PM<br />
                  Saturday: 10:00 AM - 4:00 PM<br />
                  Sunday: Closed
                </p>
              </div>
            </div>
          </div>

          {/* Contact Form */}
          <div className="bg-white rounded-lg shadow-md p-6">
            <h2 className="text-2xl font-semibold mb-6">Send us a Message</h2>
            
            <form className="space-y-4">
              <div>
                <label htmlFor="name" className="block text-sm font-medium text-gray-700 mb-1">
                  Full Name
                </label>
                <input
                  type="text"
                  id="name"
                  name="name"
                  className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                  required
                />
              </div>
              
              <div>
                <label htmlFor="email" className="block text-sm font-medium text-gray-700 mb-1">
                  Email Address
                </label>
                <input
                  type="email"
                  id="email"
                  name="email"
                  className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                  required
                />
              </div>
              
              <div>
                <label htmlFor="subject" className="block text-sm font-medium text-gray-700 mb-1">
                  Subject
                </label>
                <input
                  type="text"
                  id="subject"
                  name="subject"
                  className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                  required
                />
              </div>
              
              <div>
                <label htmlFor="message" className="block text-sm font-medium text-gray-700 mb-1">
                  Message
                </label>
                <textarea
                  id="message"
                  name="message"
                  rows={4}
                  className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                  required
                ></textarea>
              </div>
              
              <button
                type="submit"
                className="w-full bg-blue-600 text-white py-2 px-4 rounded-md hover:bg-blue-700 transition-colors"
              >
                Send Message
              </button>
            </form>
          </div>
        </div>
      </div>
    </main>
  )
}
```

---

## **STEP 7: Final Testing & Polish **

### **7.1 Test All Pages**
Navigate through all pages using the navigation:
- Home (`/`)
- About (`/about`)
- Services (`/services`)
- Contact (`/contact`)

### **7.2 Test Responsive Design**
- Resize browser window
- Check mobile view (responsive grid layouts should work)

### **7.3 Check Performance**
- Notice how fast page transitions are
- **Drupal Comparison**: No page reloads, just content changes!

---

## **🎯 Bonus Challenges (If Time Permits)**

### **Challenge 1: Add a Blog Section**
Create `app/blog/page.tsx` with a list of blog posts

### **Challenge 2: Add Image Gallery**
Create an image gallery component for showcasing work

---

**Congratulations!** You've built your first Next.js website and taken the first step in modern web development!