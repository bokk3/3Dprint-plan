Step 2: Create Your First Plan - "Project Setup"
Plan Name: "Project Setup & Configuration"
Plan Description:

Set up the foundation for the 3Dworks 3D printing landing page:
- Configure Tailwind with modern tech color palette
- Set up layout with metadata
- Create reusable utility functions
- Establish modern dark theme with glassmorphism


Task 1: Update Tailwind Configuration

Update tailwind.config.ts to include our custom color palette:
- cyan: { 400: '#00d4ff', 500: '#0ea5e9', 300: '#22d3ee' }
- purple: { 400: '#a855f7', 500: '#c026d3' }
- darkBg: '#050505', '#0a0a0f'
- emerald: { 400: '#10b981', 500: '#10b981' }

Add custom font families:
- fontFamily: { sans: ['Inter', 'sans-serif'], display: ['Space Grotesk', 'Outfit', 'sans-serif'], mono: ['JetBrains Mono', 'monospace'] }

Extend theme with these colors and minimal border-radius values.
Configure backdrop-blur utilities for glassmorphism effects.

Task 2: Configure Global Styles

Update app/globals.css:
- Set dark background (#050505, #0a0a0f gradient) as default
- White text color with proper contrast
- Smooth scrolling behavior
- Custom scrollbar styling (dark theme with cyan accent)
- Add base glassmorphism classes
- Tech-inspired subtle grid background pattern
- Minimal border-radius defaults

Task 3: Create Root Layout

Update app/layout.tsx:
- Add comprehensive metadata (title: "3Dworks - Precision 3D Printing", description, og tags)
- Set up Inter font as primary with Space Grotesk for headings
- Include viewport settings for mobile
- Dark theme by default (bg-[#050505])
- Basic structure with <html>, <body>
- Add preload for critical fonts


Task 4: Create Utility Functions

Create lib/utils.ts if it doesn't exist:
- Export 'cn' function for className merging
- Add helper functions for formatting (formatDate, formatFileSize for 3D models)
- Add utilities for 3D printing specific needs (dimensionFormatter, etc.)
