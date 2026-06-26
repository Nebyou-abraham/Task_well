Taskwell

A cross-platform productivity app for people who actually struggle to focus. Not people who want a cleaner calendar. Taskwell is built around how distracted minds work, with structure that cuts friction rather than adding more steps to an already crowded workflow.

Built under NATech Solutions LLC.


Status

In beta. Live on TestFlight (iOS) with Android in progress. App Store submission underway.


Why it exists

Most productivity apps assume you already have focus and just need organization. Taskwell doesn't. Getting started is the hard part, and most task managers make that worse with cluttered interfaces and too many configuration options.


Tech stack

LayerTechnologyFrontendReact Native, ExpoBackendFirebase (Firestore, Auth)DeploymentEAS Build (Expo Application Services)InfrastructureCloudflare (landing page + DNS)Error monitoringSentryPlatformsiOS (TestFlight), Android (Play Store, in progress)


Current beta features


Task creation and prioritization with minimal input
Focus session tracking
Low-distraction UI
User authentication via Firebase Auth
Real-time sync via Firestore



Folder structure

Taskwell
├── /src
│   ├── /components       # Reusable UI components
│   ├── /screens          # Home, Tasks, Focus, Settings
│   ├── /hooks            # Custom React hooks
│   ├── /services         # Firebase service layer
│   └── /utils            # Helper functions
├── /assets               # Icons, fonts, images
├── app.json              # Expo config
└── firebase.js           # Firebase initialization


Security


Firebase Security Rules lock data to authenticated users only
No sensitive user data stored on device
Auth tokens managed via Firebase SDK with secure storage
All API keys in environment variables, nothing hardcoded



Beta access

Landing page is live with email capture for early access signups.

For an iOS TestFlight invite: nebyouabraham11@gmail.com


About NATech Solutions LLC

NATech Solutions is an IT and SaaS company founded in March 2026. Taskwell is the first product.


Website: nebyou-abraham.com
LinkedIn: linkedin.com/in/nebyou-abraham
