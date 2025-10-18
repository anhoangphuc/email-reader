
# Design Guidelines for Electron Application

## 1. Color Palette

### Primary Colors
- Background: #1E1E1E (Dark gray)
- Surface: #2D2D2D (Lighter gray)
- Primary: #007AFF (Blue)
- Secondary: #6C757D (Muted gray)
- Accent: #00C853 (Green)

### Text Colors
- Primary Text: #FFFFFF (White)
- Secondary Text: #B0B0B0 (Light gray)
- Disabled Text: #6D6D6D (Muted)
- Links: #4DA3FF (Light blue)

### Status Colors
- Success: #00C853 (Green)
- Warning: #FFB300 (Amber)
- Error: #FF3D00 (Red)
- Info: #0091EA (Light blue)

## 2. Typography

### Font Family
- Primary: Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen-Sans, Ubuntu, Cantarell, sans-serif
- Monospace: 'Source Code Pro', Consolas, Monaco, 'Courier New', monospace

### Font Sizes
- Heading 1: 24px
- Heading 2: 20px
- Heading 3: 16px
- Body: 14px
- Small Text: 12px
- Micro Text: 10px

## 3. Layout

### Spacing
- Base unit: 8px
- Padding: 16px (2x base)
- Margins: 16px (2x base)
- Component spacing: 24px (3x base)

### Container
- Maximum width: 1200px
- Minimum width: 800px
- Default padding: 24px

### Elements
- Border radius: 4px
- Card elevation: 2px-8px shadow
- Input height: 40px
- Button height: 36px

## 4. Components

### Buttons
- Primary: Solid background (#007AFF)
- Secondary: Outlined (#6C757D)
- Danger: Solid background (#FF3D00)
- Disabled state: 60% opacity

### Input Fields
- Background: #333333
- Border: 1px solid #454545
- Focus state: 2px solid #007AFF
- Error state: 2px solid #FF3D00

### Cards
- Background: #2D2D2D
- Border: none
- Shadow: 0 2px 4px rgba(0, 0, 0, 0.2)
- Hover state: slight elevation increase

### Modals
- Background overlay: rgba(0, 0, 0, 0.75)
- Modal background: #2D2D2D
- Modal width: 480px maximum
- Border radius: 8px

## 5. Interactions

### Hover States
- Buttons: Brightness increase 10%
- Links: Underline
- Cards: Slight elevation increase
- Interactive elements: Cursor pointer

### Focus States
- Visible outline
- High contrast
- Keyboard navigation friendly

### Animations
- Duration: 200-300ms
- Easing: ease-in-out
- Subtle transitions
- Reduced motion option

## 6. Icons

### Style
- Line weight: 1.5px
- Size: 24x24px (default)
- Color: Matches text color
- Consistent rounded corners

### Usage
- Clear meaning
- Accompanied by labels where necessary
- Interactive icons: hover state
- Proper spacing: 8px from text

## 7. Accessibility

### Contrast
- Minimum ratio: 4.5:1
- Preferred ratio: 7:1
- Test all color combinations
- High contrast mode support

### Focus Indicators
- Visible focus states
- Clear tab order
- Skip navigation links
- Keyboard accessible

## 8. Responsive Design

### Breakpoints
- Small: 600px
- Medium: 900px
- Large: 1200px
- Extra Large: 1800px

### Adaptations
- Fluid typography
- Flexible layouts
- Touch-friendly targets
- Consistent spacing across devices
