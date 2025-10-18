# React.js Development Guidelines

## 1. Component Architecture

### Component Organization
- Use functional components with hooks as the default approach
- Break down complex UI into smaller, reusable components
- Keep components focused on a single responsibility
- Implement proper component hierarchy and composition
- Use meaningful component names that reflect their purpose

### Component Structure
- Place related components in dedicated directories
- Maintain consistent file naming: `ComponentName.tsx`
- Co-locate component-specific styles and tests
- Keep components reasonably sized (under 250 lines)

## 2. State Management

### Local State
- Use `useState` for simple component-level state
- Implement `useReducer` for complex state logic
- Keep state as close as possible to where it's needed
- Avoid redundant state, derive when possible

### Global State
- Choose appropriate state management solution based on needs:
  - Context API for simple shared state
  - Redux/MobX for complex applications
  - React Query for server state
- Maintain clear state organization and documentation

## 3. Performance Optimization

### Rendering Optimization
- Use React.memo() for expensive components
- Implement useMemo() for complex calculations
- Apply useCallback() for function props
- Avoid unnecessary re-renders
- Use proper key props in lists

### Code Splitting
- Implement lazy loading for routes
- Split large components into chunks
- Use dynamic imports for heavy features
- Optimize bundle size

## 4. Best Practices

### Code Organization
- Follow consistent file structure
- Implement proper error boundaries
- Use TypeScript for better type safety
- Maintain clear component interfaces
- Document complex logic and components

### Testing
- Write unit tests for components
- Implement integration tests for features
- Use React Testing Library
- Maintain good test coverage
- Test error scenarios

### Accessibility
- Use semantic HTML elements
- Implement proper ARIA attributes
- Ensure keyboard navigation
- Test with screen readers
- Follow WCAG guidelines

## 5. Development Workflow

### Code Quality
- Use ESLint for code linting
- Implement Prettier for formatting
- Follow consistent coding standards
- Regular code reviews
- Maintain documentation

### Project Setup
- Use Create React App or Next.js
- Implement proper development environment
- Configure build optimization
- Set up CI/CD pipeline
- Regular dependency updates

## 6. Internationalization (i18n)

### Multi-language Support
- Support both English and Vietnamese languages
- Use react-i18next or react-intl for internationalization
- Implement language switching functionality
- Store language preference in local storage
- Provide language selector in UI

### Translation Management
- Organize translation files by feature/module
- Structure: `locales/en/`, `locales/vi/`
- Use JSON format for translation files
- Keep translation keys semantic and descriptive
- Maintain translation consistency across the app

### Implementation Guidelines
- Use translation hooks in components: `useTranslation()`
- Extract all user-facing text into translation files
- Handle pluralization rules properly
- Support date/time formatting per locale
- Format numbers and currencies appropriately

### Best Practices
- Avoid hardcoded strings in components
- Test UI with both languages
- Consider text expansion (Vietnamese can be longer)
- Handle RTL gracefully (future-proofing)
- Provide fallback translations

## 7. Security Considerations

### Data Protection
- Sanitize user inputs
- Protect against XSS attacks
- Secure API communications
- Implement proper authentication
- Handle sensitive data carefully

### Error Handling
- Implement global error boundary
- Handle API errors gracefully
- Provide user-friendly error messages (in user's language)
- Log errors appropriately
- Maintain error recovery mechanisms
