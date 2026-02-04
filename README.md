# Cromwell CMS

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/node-12--16-brightgreen.svg)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-4.8.4-blue.svg)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-13.4.4-black.svg)](https://nextjs.org/)

**A modern, open-source CMS built with TypeScript, Node.js, React, and Next.js**

[Features](#-features) • [Quick Start](#-quick-start) • [Documentation](#-documentation) • [Architecture](#-architecture) • [Contributing](#-contributing)

</div>

---

## 📖 Overview

Cromwell CMS is a headless, plugin-based content management system that brings the power of modern web technologies to content creators and developers. Built with full-stack JavaScript/TypeScript, it combines the flexibility of headless CMSs with the user-friendliness of traditional platforms like WordPress.

### Why Cromwell CMS?

- **🚀 Modern Tech Stack**: Built with TypeScript, Node.js, React, Next.js, NestJS, and TypeORM
- **⚡ Lightning Fast**: Leverages Next.js incremental static regeneration for blazing-fast performance
- **🔌 Extensible**: Rich plugin architecture supporting custom NestJS controllers, GraphQL resolvers, and TypeORM entities
- **🎨 Theme System**: Install and switch themes with GUI, no deployment required
- **🛠️ Developer Friendly**: Full TypeScript support, hot reload, and modern development workflow
- **👥 User Friendly**: WordPress-like admin panel with drag-and-drop theme editor
- **🔍 SEO Optimized**: Statically pre-rendered HTML, customizable meta tags, auto-generated sitemaps
- **🗄️ Database Agnostic**: Support for MySQL, PostgreSQL, MariaDB, and SQLite

---

## ✨ Features

### For Developers

- **Microservice Architecture**: Independent services that can be deployed separately
- **GraphQL & REST APIs**: Flexible API options with full extension support via plugins
- **Plugin System**: Export custom controllers, resolvers, entities, and widgets
- **Hot Module Replacement**: Fast development with instant updates
- **Modern Stack**: TypeScript, NestJS, TypeORM, Apollo Server, Next.js, React
- **Monorepo with Lerna**: Organized workspace with independent versioning
- **Docker Support**: Ready-to-use Docker configurations
- **CLI Tools**: Powerful command-line interface for project management

### For Content Creators

- **E-commerce & Blogging**: Full-featured online store and blog platform out of the box
- **Visual Theme Editor**: Drag-and-drop page builder for easy customization
- **Block-Based Editor**: Modern content editor powered by [Editor.js](https://editorjs.io/)
- **Plugin Marketplace**: Install and manage plugins directly from admin panel
- **Data Migration**: Import content from other platforms via Excel
- **Payment Integration**: Built-in support for Stripe, PayPal
- **Email Marketing**: Newsletter plugin for subscriber management
- **Analytics Dashboard**: Built-in analytics and reporting

---

## 🚀 Quick Start

### Prerequisites

- **Node.js**: v12-16
- **Python**: Required for node-gyp
- **node-gyp**: `npm install -g node-gyp`
- **Yarn**: Recommended package manager

### Installation

```bash
# Clone the repository
git clone https://github.com/CromwellCMS/Cromwell.git

# Navigate to the directory
cd Cromwell

# Build and install (no need to run npm install separately)
npm run build

# Start the CMS
yarn cromwell start
```

The CMS will be available at `http://localhost:4016`

### Configuration

By default, Cromwell CMS uses SQLite. To use other databases:

1. Copy `cmsconfig.json.dev-example` to `cmsconfig.json`
2. Rename the desired database property (e.g., `orm-mariadb` → `orm`)
3. Configure connection details

**Development Databases:**

```bash
# Start MariaDB
npm run docker:start-dev-mariadb

# Start PostgreSQL
npm run docker:start-dev-postgres
```

---

## 🏗️ Architecture

Cromwell CMS follows a microservice architecture with the following core services:

### 1. API Server & Proxy (`@cromwell/server`)
- **Port**: 4016
- **Path**: `system/server`
- **Features**:
  - FastAPI-based REST API
  - GraphQL API with Apollo Server
  - Request routing and proxy
  - Swagger documentation at `/api/api-docs`
  - GraphQL playground at `/api/graphql`

### 2. Renderer (`@cromwell/renderer`)
- **Port**: 4128
- **Path**: `system/renderer`
- **Features**:
  - Next.js server for theme rendering
  - Incremental static regeneration
  - Server-side rendering
  - Static optimization

### 3. Admin Panel (`@cromwell/admin-panel`)
- **Port**: 4064
- **Path**: `system/admin`
- **Features**:
  - React-based admin interface
  - Theme and plugin management
  - Content editor
  - Visual page builder
  - Analytics dashboard

### 4. Manager (`@cromwell/cms`)
- **Path**: `system/manager`
- **Features**:
  - Service orchestration
  - Process management
  - Configuration handling
  - Hot reload coordination

### 5. CLI (`@cromwell/cli`)
- **Path**: `system/cli`
- **Features**:
  - Project scaffolding
  - Theme and plugin development tools
  - Build and deployment utilities

### 6. Utils (`@cromwell/utils`)
- **Path**: `system/utils`
- **Features**:
  - Module bundler
  - Package compiler
  - Dependency management

---

## 📦 Project Structure

```
Cromwell/
├── system/                    # Core system packages
│   ├── core/                 # Core libraries
│   │   ├── common/          # @cromwell/core - Shared utilities
│   │   ├── backend/         # @cromwell/core-backend - Backend core
│   │   └── frontend/        # @cromwell/core-frontend - Frontend core
│   ├── admin/               # @cromwell/admin-panel - Admin interface
│   ├── server/              # @cromwell/server - API server
│   ├── renderer/            # @cromwell/renderer - Next.js renderer
│   ├── manager/             # @cromwell/cms - Service manager
│   ├── cli/                 # @cromwell/cli - CLI tools
│   └── utils/               # @cromwell/utils - Build utilities
├── plugins/                  # Official plugins
│   ├── main-menu/           # Navigation menu plugin
│   ├── newsletter/          # Email subscription plugin
│   ├── product-filter/      # Product filtering
│   ├── product-showcase/    # Product display plugin
│   ├── stripe/              # Stripe payment integration
│   ├── paypal/              # PayPal payment integration
│   └── marqo/               # Marqo search integration
├── themes/                   # Official themes
│   ├── store/               # @cromwell/theme-store - E-commerce theme
│   └── blog/                # @cromwell/theme-blog - Blog theme
├── toolkits/                 # Development toolkits
│   └── commerce/            # E-commerce utilities
├── website/                  # Documentation website
└── docker/                   # Docker configurations
```

---

## 🛠️ Development

### Available Scripts

```bash
# Development
npm run dev                   # Start all services in development mode
npm run build                 # Build all packages
npm run build:system          # Build system packages only
npm run build:core            # Build core packages only

# Testing
npm run test                  # Run all tests
npm run test:server           # Test server
npm run test:admin            # Test admin panel
npm run test:frontend         # Test frontend
npm run test:backend          # Test backend

# Code Quality
npm run format                # Format code with Prettier
npm run typecheck             # TypeScript type checking

# Package Management
npm run lerna:patch           # Bump patch version
npm run lerna:publish         # Publish packages

# Docker
npm run docker:build          # Build Cromwell Docker image
npm run docker:build-maria    # Build MariaDB Docker image
npm run docker:prune-builder  # Clean Docker builder cache
```

### Development Mode

Start individual services in development mode:

```bash
# API Server with hot reload
yarn crw s --sv s --dev

# Admin Panel with hot reload
yarn crw s --sv a --dev

# Renderer with hot reload
yarn crw s --sv r --dev
```

### Working with Packages

```bash
# Watch core packages for changes
cd system/core/common && npm run watch
cd system/core/backend && npm run watch
cd system/core/frontend && npm run watch
```

---

## 🔌 Plugins

Cromwell CMS features a powerful plugin system that allows you to extend functionality:

### Official Plugins

- **main-menu**: Navigation menu management
- **newsletter**: Email subscription and campaigns
- **product-filter**: Advanced product filtering
- **product-showcase**: Product display widgets
- **stripe**: Stripe payment gateway
- **paypal**: PayPal payment gateway
- **marqo**: Advanced search with Marqo

### Plugin Development

Plugins can export:

- Custom NestJS controllers
- TypeGraphQL resolvers
- TypeORM entities
- React widgets for admin panel
- Frontend components for themes

[Learn more about plugin development](https://cromwellcms.com/docs/development/plugin-development/)

---

## 🎨 Themes

### Official Themes

- **@cromwell/theme-store**: Full-featured e-commerce theme
- **@cromwell/theme-blog**: Modern blogging theme

### Theme Development

Themes are Next.js applications built with Cromwell CLI:

1. Create your Next.js app
2. Follow Next.js static optimization practices
3. Build with Cromwell CLI
4. Publish as npm package

Themes can be customized via the admin panel's drag-and-drop editor without code changes.

---

## 📚 Documentation

- **Official Documentation**: [cromwellcms.com/docs](https://cromwellcms.com/docs)
- **API Documentation**: Available at `/api/api-docs` when running
- **GraphQL Playground**: Available at `/api/graphql` when running
- **Core Development Guide**: [system/README.md](system/README.md)

---

## 🤝 Contributing

We welcome contributions from the community! Please read our [Contributing Guide](CONTRIBUTING.md) before submitting pull requests.

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes with conventional commits
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Setup

See the [Core Development Guide](system/README.md) for detailed setup instructions.

### Community

- **Discord**: [Join our Discord server](https://discord.com/invite/mxmJNSZ2gn)
- **Issues**: [Report bugs or request features](https://github.com/CromwellCMS/Cromwell/issues)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

Built with amazing open-source technologies:

- [Next.js](https://nextjs.org/) - React framework
- [NestJS](https://nestjs.com/) - Progressive Node.js framework
- [TypeORM](https://typeorm.io/) - ORM for TypeScript
- [Apollo Server](https://www.apollographql.com/) - GraphQL server
- [Material-UI](https://mui.com/) - React component library
- [Editor.js](https://editorjs.io/) - Block-style editor

---

## 🌟 Support

If you find Cromwell CMS helpful, please consider:

- ⭐ Starring the repository
- 🐛 Reporting bugs and issues
- 📝 Contributing to documentation
- 💡 Sharing feature ideas
- 🔌 Building plugins and themes

---

<div align="center">

**[Website](https://cromwellcms.com)** • **[Documentation](https://cromwellcms.com/docs)** • **[Discord](https://discord.com/invite/mxmJNSZ2gn)** • **[GitHub](https://github.com/CromwellCMS/Cromwell)**

Made with ❤️ by [Astrex LLC](https://github.com/CromwellCMS) and [contributors](https://github.com/CromwellCMS/Cromwell/graphs/contributors)

</div>
