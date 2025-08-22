# PBS Hub - Firebase Backend

A comprehensive Firebase backend for the PBS Hub application, providing authentication, data storage, and team collaboration features.

## Project Structure

```
pbshub-app/
├── config/                 # Configuration files
│   ├── app-config.json    # Application configuration
│   └── environment.json   # Environment-specific settings
├── sample-data/           # Sample data for Firestore
│   ├── users.json         # User profiles
│   ├── abc-data.json      # ABC data entries
│   └── teams.json         # Team information
├── schemas/               # JSON schemas for data validation
│   ├── user-schema.json   # User profile schema
│   ├── abc-data-schema.json # ABC data schema
│   └── team-schema.json   # Team schema
├── firebase.json          # Firebase configuration
├── firestore.rules        # Firestore security rules
├── firestore.indexes.json # Firestore composite indexes
├── package.json          # Node.js dependencies and scripts
└── .gitignore           # Git ignore rules
```

## Features

- **Authentication**: Firebase Auth integration with role-based access
- **Firestore Database**: Real-time data synchronization with security rules
- **Team Collaboration**: Multi-user team management and sharing
- **File Storage**: Secure file uploads and downloads
- **Real-time Updates**: Live data synchronization across clients

## Configuration

### Environment Setup

The project supports multiple environments (development, staging, production) with separate Firebase projects. Configure your environment in `config/environment.json`.

### Application Settings

Modify `config/app-config.json` to customize application behavior, including:
- Feature flags
- Security settings
- Usage limits
- API configuration

## Sample Data

The `sample-data/` directory contains example data structures for:
- User profiles with preferences and roles
- ABC data entries with metrics and trends
- Team configurations with settings and permissions

## JSON Schemas

Use the schemas in the `schemas/` directory to validate data structures:
- `user-schema.json`: User profile validation
- `abc-data-schema.json`: Data entry validation
- `team-schema.json`: Team configuration validation

## Development

### Prerequisites

- Node.js 18+
- Firebase CLI
- Git

### Installation

1. Install dependencies:
```bash
npm install
```

2. Set up Firebase:
```bash
firebase login
firebase init
```

3. Configure environment variables as needed

### Available Scripts

- `npm run serve` - Start local development server
- `npm run deploy` - Deploy to Firebase
- `npm run emulators` - Start Firebase emulators
- `npm test` - Run tests
- `npm run lint` - Run ESLint

## Deployment

1. Configure your Firebase project in `config/environment.json`
2. Run deployment:
```bash
npm run deploy
```

## Security

- Firestore security rules are defined in `firestore.rules`
- Authentication is handled by Firebase Auth
- File uploads have size limits configured in `config/app-config.json`

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

MIT License - see LICENSE file for details
