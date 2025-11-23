Step 6: Create Plan 3 - "Hero Section"
Plan Name: "Hero Section - Main Landing"
Plan Description:
Create an impactful, full-screen hero section that immediately captures
attention with bold typography, dynamic animations, and modern tech aesthetic.

Tasks:
Task 1: Hero Component Structure
Create components/sections/Hero.tsx:
- Full viewport height (min-h-screen)
- Dark background (bg-[#050505]) with subtle gradient overlay
- Centered content with max-width container
- Flex layout for vertical/horizontal centering
- Tech-inspired grid pattern background (subtle, using CSS or SVG)

Task 2: Hero Content & Typography
Add hero content:
- Main headline: "Precision 3D Printing for Your Vision" (text-6xl md:text-7xl, font-display, gradient text cyan to purple)
- Subheadline: "From rapid prototyping to custom manufacturing - we bring your ideas to life with cutting-edge 3D printing technology" (text-xl, text-zinc-400)
- Two CTA buttons:
  * Primary: "Explore Portfolio" (bg-cyan-500 hover:bg-cyan-400 with glow effect)
  * Secondary: "Upload Design" (border border-cyan-500/50 hover:bg-cyan-500/10 backdrop-blur)
- Use proper spacing and typography hierarchy
- Sharp corners (rounded-md maximum)

Task 3: Hero Background Effect
Add visual interest:
- Animated grid pattern overlay (subtle, tech-inspired)
- Floating 3D geometric shapes with subtle parallax
- Gradient orbs with blur effects (cyan and purple)
- Keep it subtle, not distracting
- Use transform-gpu for performance

Task 4: Hero Animations
Add Framer Motion animations:
- Fade in + slide up main headline (delay 0.2s)
- Fade in subheadline (delay 0.4s)
- Fade in buttons with scale effect (delay 0.6s)
- Parallax effect on scroll for background elements
- All with smooth easing (ease-out)
- Respect prefers-reduced-motion

Task 5: Update Homepage
Update app/page.tsx:
- Import Hero component
- Add Hero as first section
- Basic page structure with <main> tag
- Proper metadata for SEO