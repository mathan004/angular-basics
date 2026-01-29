my-app/
│
├── src/                     # Main source code
│   ├── app/                 # Application code (components, services)
│   │   ├── app.component.ts      # Root component logic
│   │   ├── app.component.html    # Root component UI
│   │   ├── app.component.css     # Root component styles
│   │   ├── app.module.ts         # Root module (old style)
│   │   ├── app.routes.ts         # Routes (new Angular)
│   │   └── main.ts               # App entry point
│   │
│   ├── assets/              # Images, icons, files
│   ├── environments/        # Environment configs (dev, prod)
│   ├── index.html           # Main HTML file
│   ├── styles.css           # Global styles
│   └── main.ts              # Bootstrap Angular app
│
├── angular.json             # Angular configuration
├── package.json             # Dependencies & scripts
├── tsconfig.json            # TypeScript config
├── tsconfig.app.json        # App TS config
├── tsconfig.spec.json       # Test TS config
├── node_modules/            # Installed packages
├── .gitignore               # Git ignore file
├── README.md                # Project info
└── karma.conf.js            # Test config (if included)
