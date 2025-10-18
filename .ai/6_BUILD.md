# Build & Deployment Guidelines

## 1. Prerequisites

### Required Software
- **Node.js**: Version 20.x or higher
- **npm**: Version 9.x or higher (comes with Node.js)
- **Git**: Latest stable version
- **OS-specific tools**:
  - **macOS**: Xcode Command Line Tools
  - **Windows**: Windows Build Tools or Visual Studio 2019+

### Verification
```bash
node --version    # Should be 20.x or higher
npm --version     # Should be 9.x or higher
git --version     # Any recent version
```

## 2. Initial Setup

### Clone & Install
```bash
# Clone the repository
git clone <repository-url>
cd email-reader

# Install dependencies
npm install

# Install Electron Builder (if not in devDependencies)
npm install --save-dev electron-builder
```

### Environment Configuration
```bash
# Copy environment template
cp .env.example .env

# Edit .env file with necessary configurations
# - API keys (if any)
# - Email service configurations
# - Development vs production settings
```

## 3. Local Development

### Development Mode
```bash
# Start the application in development mode
npm run dev

# Or separately run main and renderer processes
npm run dev:main      # Compile and watch main process
npm run dev:renderer  # Start React dev server
npm run electron      # Launch Electron
```

### Development Features
- **Hot Module Replacement (HMR)** for React components
- **Auto-reload** for main process changes
- **DevTools** enabled by default
- **Source maps** for easier debugging

### Debug Mode
```bash
# Run with debug logging
DEBUG=* npm run dev

# Or with specific namespaces
DEBUG=email-reader:* npm run dev
```

## 4. Testing

### Unit Tests
```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

### Integration Tests
```bash
# Run integration tests
npm run test:integration

# Run E2E tests (Electron-specific)
npm run test:e2e
```

### Linting & Code Quality
```bash
# Run ESLint
npm run lint

# Fix auto-fixable issues
npm run lint:fix

# Run TypeScript type checking
npm run type-check

# Format code with Prettier
npm run format
```

## 5. Building for Production

### Pre-build Checklist
- [ ] Update version in `package.json`
- [ ] Update `CHANGELOG.md`
- [ ] Run all tests: `npm test`
- [ ] Run linter: `npm run lint`
- [ ] Check TypeScript: `npm run type-check`
- [ ] Test build locally before distribution

### Build Commands

#### Build for Current Platform
```bash
# Build for your current OS
npm run build
```

#### Build for Specific Platforms

**macOS**
```bash
# Build for macOS (Intel)
npm run build:mac

# Build for macOS (Apple Silicon)
npm run build:mac:arm64

# Build universal binary (Intel + Apple Silicon)
npm run build:mac:universal

# Build DMG only
npm run build:mac:dmg
```

**Windows**
```bash
# Build for Windows (64-bit)
npm run build:win

# Build for Windows (32-bit)
npm run build:win:32

# Build NSIS installer
npm run build:win:nsis

# Build portable version
npm run build:win:portable
```

**Linux** (Optional)
```bash
# Build for Linux
npm run build:linux

# Build AppImage
npm run build:linux:appimage

# Build DEB package
npm run build:linux:deb
```

#### Build for All Platforms
```bash
# Build for Windows and macOS (requires macOS host for Mac builds)
npm run build:all
```

### Build Output
```
dist/
├── mac/
│   ├── Email-Reader.app
│   └── Email-Reader.dmg
├── win/
│   ├── Email-Reader Setup.exe
│   └── Email-Reader-portable.exe
└── linux/
    ├── Email-Reader.AppImage
    └── Email-Reader.deb
```

## 6. Configuration

### electron-builder.json
```json
{
  "appId": "com.yourcompany.email-reader",
  "productName": "Email Reader",
  "directories": {
    "output": "dist",
    "buildResources": "build"
  },
  "files": [
    "dist-electron/**/*",
    "dist-react/**/*",
    "node_modules/**/*",
    "package.json"
  ],
  "mac": {
    "target": ["dmg", "zip"],
    "category": "public.app-category.productivity",
    "icon": "build/icon.icns",
    "hardenedRuntime": true,
    "gatekeeperAssess": false,
    "entitlements": "build/entitlements.mac.plist",
    "entitlementsInherit": "build/entitlements.mac.plist"
  },
  "win": {
    "target": ["nsis", "portable"],
    "icon": "build/icon.ico"
  },
  "nsis": {
    "oneClick": false,
    "allowToChangeInstallationDirectory": true,
    "createDesktopShortcut": true,
    "createStartMenuShortcut": true
  },
  "linux": {
    "target": ["AppImage", "deb"],
    "category": "Office",
    "icon": "build/icons"
  }
}
```

### Package.json Scripts
```json
{
  "scripts": {
    "dev": "concurrently \"npm run dev:main\" \"npm run dev:renderer\"",
    "dev:main": "webpack --config webpack.main.config.js --watch",
    "dev:renderer": "vite",
    "electron": "electron .",
    "build": "npm run build:main && npm run build:renderer",
    "build:main": "webpack --config webpack.main.config.js --mode production",
    "build:renderer": "vite build",
    "build:mac": "electron-builder --mac",
    "build:mac:arm64": "electron-builder --mac --arm64",
    "build:mac:universal": "electron-builder --mac --universal",
    "build:win": "electron-builder --win --x64",
    "build:win:32": "electron-builder --win --ia32",
    "build:linux": "electron-builder --linux",
    "build:all": "electron-builder --mac --win --linux",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:e2e": "playwright test",
    "lint": "eslint src --ext .ts,.tsx",
    "lint:fix": "eslint src --ext .ts,.tsx --fix",
    "type-check": "tsc --noEmit",
    "format": "prettier --write \"src/**/*.{ts,tsx,json,css,md}\""
  }
}
```

## 7. Code Signing & Notarization

### macOS Code Signing
```bash
# Set environment variables
export CSC_LINK=/path/to/certificate.p12
export CSC_KEY_PASSWORD=certificate_password

# Build with signing
npm run build:mac
```

### macOS Notarization
```bash
# Set Apple credentials
export APPLE_ID=your@email.com
export APPLE_ID_PASSWORD=app-specific-password
export APPLE_TEAM_ID=your-team-id

# Build and notarize
npm run build:mac
```

### Windows Code Signing
```bash
# Set certificate path
export CSC_LINK=/path/to/certificate.pfx
export CSC_KEY_PASSWORD=certificate_password

# Build with signing
npm run build:win
```

## 8. Continuous Integration / Continuous Deployment

### GitHub Actions Example
```yaml
# .github/workflows/build.yml
name: Build and Release

on:
  push:
    tags:
      - 'v*'

jobs:
  build:
    strategy:
      matrix:
        os: [macos-latest, windows-latest]
    
    runs-on: ${{ matrix.os }}
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Build
        run: npm run build
        env:
          CSC_LINK: ${{ secrets.CSC_LINK }}
          CSC_KEY_PASSWORD: ${{ secrets.CSC_KEY_PASSWORD }}
      
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: ${{ matrix.os }}-build
          path: dist/
```

## 9. Distribution

### Manual Distribution
1. Upload build artifacts to hosting service
2. Create release notes in both English and Vietnamese
3. Update download page with new version
4. Notify users through update mechanism

### Auto-update Configuration
```json
// In electron-builder.json
{
  "publish": {
    "provider": "github",
    "owner": "your-username",
    "repo": "email-reader"
  }
}
```

### Update Server
- Use `electron-updater` for automatic updates
- Configure update server URL
- Implement update notification UI
- Support delta updates for smaller downloads

## 10. Performance Optimization

### Build Optimization
- Enable code minification
- Tree shaking for unused code
- Asset optimization (images, fonts)
- Bundle size analysis

### Build Analysis
```bash
# Analyze bundle size
npm run build -- --analyze

# Check package size
npx bundlesize

# Audit dependencies
npm audit
```

## 11. Troubleshooting

### Common Build Issues

**Issue: Native modules compilation fails**
```bash
# Rebuild native modules for Electron
npm run rebuild
# Or
./node_modules/.bin/electron-rebuild
```

**Issue: Code signing fails on macOS**
```bash
# Verify certificate
security find-identity -v -p codesigning

# Check keychain access
security unlock-keychain -p <password> ~/Library/Keychains/login.keychain
```

**Issue: Build artifacts too large**
- Review `files` configuration in electron-builder.json
- Exclude unnecessary files
- Use `asar` archives
- Remove dev dependencies from production build

**Issue: Different behavior in dev vs production**
- Check NODE_ENV environment variable
- Verify file paths (use `app.getAppPath()`)
- Check CSP settings
- Review webpack configurations

## 12. Version Management

### Versioning Strategy
- Follow Semantic Versioning (SemVer): `MAJOR.MINOR.PATCH`
- Update version in `package.json`
- Tag releases in git: `git tag v1.0.0`
- Maintain CHANGELOG.md

### Release Checklist
- [ ] Update version number
- [ ] Update CHANGELOG.md
- [ ] Run full test suite
- [ ] Build for all platforms
- [ ] Test installers on target OS
- [ ] Code sign all artifacts
- [ ] Create GitHub release
- [ ] Upload build artifacts
- [ ] Update documentation
- [ ] Announce release to users (EN & VI)

## 13. Security Best Practices

### Build Security
- Use lock files (`package-lock.json`)
- Regularly update dependencies
- Scan for vulnerabilities: `npm audit`
- Enable CSP in production
- Strip debug symbols in production
- Use environment variables for secrets
- Never commit credentials or certificates

### Pre-release Security Check
```bash
# Audit dependencies
npm audit fix

# Check for outdated packages
npm outdated

# Scan for security issues
npx snyk test
```

