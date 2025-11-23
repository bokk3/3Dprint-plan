Create Plan 5 - "Services Section"
Plan Name: "Services Overview Cards"
Plan Description:
Create an engaging services section with animated glassmorphism cards
highlighting the main 3D printing service offerings.

Tasks:
Task 1: Services Data

Create lib/services-data.ts:
- Array of 4-5 services
- Each: title, description, icon name (from lucide-react)
- Services: Rapid Prototyping, Custom Manufacturing, Product Design, Material Consultation, Small Batch Production
- Include technical specs for each (precision, materials, turnaround time)

Task 2: Service Card Component

Create components/sections/Services/ServiceCard.tsx:
- Glassmorphism card (bg-white/5 backdrop-blur-md border border-white/10)
- Hover effect: lift + glow (hover:border-cyan-500/50 hover:-translate-y-2)
- Icon at top (lucide-react, cyan-400 color in gradient background circle)
- Title (font-display, text-white)
- Description (text-zinc-400)
- Sharp corners (rounded-md)
- Smooth transitions with transform-gpu

Task 3: Services Section
Create components/sections/Services.tsx:
- Section heading: "Our Services" (gradient text cyan to purple)
- Subheading: "Cutting-edge 3D printing solutions"
- Grid of ServiceCard components
- 2 cols tablet, 3-4 desktop
- Scroll-triggered stagger animations (Framer Motion viewport)
- Dark background with subtle tech pattern
- Responsive spacing (py-20 px-4)


Task 4: Add to Homepage

Update app/page.tsx:
- Add Services section after Portfolio
- Ensure smooth section transitions