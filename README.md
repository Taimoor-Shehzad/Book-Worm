# 📚 Book-Worm

Book-Worm is a cross-platform book recommendation app built with Expo and React Native. Readers can create an account, discover recommendations shared by the community, publish their own books with ratings and photos, and manage their profile and recommendations.

<p align="center">
  <img src="./assets/images/i.png" alt="Book-Worm app artwork" width="180">
</p>

## ✨ Features

- **Account authentication** — register and log in with email and password
- **Persistent sessions** — authenticated users remain signed in using AsyncStorage
- **Community feed** — browse book recommendations in a paginated, pull-to-refresh feed
- **Book recommendations** — share a title, cover image, 1–5 star rating, and review
- **Image selection** — choose book photos from the device image library
- **Personal profile** — view user details and all recommendations created by the signed-in account
- **Recommendation management** — delete your own recommendations with confirmation
- **Responsive navigation** — authentication and tab-based routes powered by Expo Router
- **Polished mobile UI** — custom themes, reusable screens, loading states, icons, and safe-area support
- **Cross-platform support** — Android, iOS, and web targets

## 📱 App Screens

| Screen | Description |
| --- | --- |
| Login | Sign in with an existing account and toggle password visibility |
| Sign up | Create an account with a full name, email, and password |
| Home | Browse community recommendations with pull-to-refresh and infinite pagination |
| Create | Add a book title, image, rating, and caption |
| Profile | View account information, recommendation count, and delete shared recommendations |

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| [Expo](https://expo.dev/) SDK 57 | Mobile and web application tooling |
| [React Native](https://reactnative.dev/) 0.86 | Cross-platform UI framework |
| [React](https://react.dev/) 19 | Component-based application UI |
| [TypeScript](https://www.typescriptlang.org/) | Typed application routes and components |
| [Expo Router](https://docs.expo.dev/router/introduction/) | File-based navigation |
| [Zustand](https://zustand.docs.pmnd.rs/) | Authentication state management |
| [AsyncStorage](https://react-native-async-storage.github.io/async-storage/) | Persisted user and token storage |
| [Expo Image](https://docs.expo.dev/versions/latest/sdk/image/) | Optimized image rendering |
| [Expo Image Picker](https://docs.expo.dev/versions/latest/sdk/imagepicker/) | Device image selection |
| [Expo Reanimated](https://docs.swmansion.com/react-native-reanimated/) | Smooth UI animations |
| [Ionicons](https://ionic.io/ionicons) | Interface icons |

## 🏗️ Architecture

The app uses Expo Router file-based routing. Authentication routes and signed-in tab routes are kept in separate route groups:

```text
src/app/
├── (auth)/              # Login and sign-up routes
├── (tabs)/              # Authenticated app routes
├── _layout.tsx          # Root layout and auth guard
store/                   # Zustand authentication store
components/              # Shared UI components
constants/               # API and theme constants
assets/Styles/           # Screen-specific styles
assets/images/           # App and navigation assets
assets/fonts/            # Custom fonts
lib/                     # Shared utility functions
```

The authentication store owns the session state and persists the user and bearer token in AsyncStorage. The root layout restores the session, shows the splash screen until fonts load, and redirects users between authentication and tab routes.

## 🔌 Backend API

Book-Worm uses a hosted REST API:

```text
https://book-worm-backend-ex7m.onrender.com/api
```

The API is configured in [`constants/api.ts`](./constants/api.ts). The app uses bearer-token authentication for protected requests.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/auth/register` | Create an account |
| `POST` | `/auth/login` | Authenticate a user |
| `GET` | `/books?page=<page>&limit=<limit>` | Fetch paginated community recommendations |
| `POST` | `/books` | Create a book recommendation |
| `GET` | `/books/user` | Fetch recommendations created by the signed-in user |
| `DELETE` | `/books/:id` | Delete a recommendation owned by the signed-in user |

> The backend service is hosted on Render and may take a short time to respond after an inactive period.

## 🚀 Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- An Android emulator, iOS simulator, or Expo Go on a physical device
- macOS is required to build or run the iOS app locally

### 1. Clone the repository

```bash
git clone https://github.com/Taimoor-Shehzad/Book-Worm.git
cd Book-Worm
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start Expo

```bash
npm start
```

After Expo starts, press:

- `a` to open Android
- `i` to open iOS
- `w` to open the web version
- Scan the QR code with Expo Go on a physical device

### Platform commands

```bash
npm run android
npm run ios
npm run web
```

### Lint the project

```bash
npm run lint
```

## 📦 Native Builds

The repository includes EAS configuration in [`eas.json`](./eas.json) and Expo application settings in [`app.json`](./app.json).

App identifiers are configured as:

- **Android:** `com.taimoorahmed.BookWorm`
- **iOS:** `com.taimoorahmed.BookWorm`
- **Expo scheme:** `bookworm`

To create native binaries, install and authenticate with the EAS CLI, then use the profiles in `eas.json`:

```bash
npm install -g eas-cli
eas login
eas build --platform android --profile preview
eas build --platform ios --profile preview
```

## 🗂️ Project Structure

```text
Book-Worm/
├── assets/
│   ├── Styles/          # Auth, home, create, and profile styles
│   ├── fonts/           # Custom application fonts
│   └── images/          # Icons, splash images, and tab assets
├── components/          # Loader and safe-screen components
├── constants/
│   ├── api.ts           # Hosted API base URL
│   └── colors.ts        # Shared color palette
├── lib/                 # Date and formatting utilities
├── src/app/
│   ├── (auth)/          # Login and registration screens
│   ├── (tabs)/          # Home, create, and profile screens
│   └── _layout.tsx      # Root layout and auth routing
├── store/
│   └── authStore.js     # Zustand authentication state
├── app.json             # Expo configuration
├── eas.json             # EAS build profiles
├── package.json         # Dependencies and npm scripts
└── tsconfig.json        # TypeScript path configuration
```

## 🧪 Development Notes

- Expo Router routes are located under `src/app/`.
- `@/` is configured as an alias for the project source root where TypeScript paths apply.
- Authentication is routed centrally in `src/app/_layout.tsx` based on the persisted user and token.
- Images are converted to base64 data URLs before being submitted to the backend.
- The home feed loads five recommendations per page and automatically requests the next page near the end of the list.
- Pull-to-refresh resets the home feed to page one.
- Theme colors are centralized in `constants/colors.ts`.

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. Make and test your changes
4. Commit your work:

   ```bash
   git commit -m "Add: describe your change"
   ```

5. Push the branch:

   ```bash
   git push origin feature/your-feature-name
   ```

6. Open a pull request with a clear summary and testing steps

Please keep code formatted, use descriptive names, and avoid committing secrets or environment-specific credentials.

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

## 👤 Author

Created and maintained by [Taimoor Shehzad](https://github.com/Taimoor-Shehzad).
