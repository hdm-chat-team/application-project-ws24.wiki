

#### **Context:**
The frontend is implemented as a Single Page Application (SPA) using [Vite](https://vite.dev) and [React](https://react.dev). The application is designed with a local-first approach, using Dexie.js as the IndexedDB wrapper to manage local data storage.

#### **Components:**

1. **React Framework:**
   - The frontend is built using React, which provides a component-based architecture for building user interfaces.
   - Example component: `app/frontend/src/components/ui/sidebar.tsx` defines a sidebar component using React.
2. **Component library**
   - The base components for out UI are derived from  shadcn/ui to keep usability and accesibility while having full control over our design system.


2. **Routing:**
   - The application uses [Tanstack Router](https://tanstack.com/router/) for managing SPA routes.
   - Routes are defined in `app/frontend/src/routes/_app/new/index.tsx`.

3. **State Management:**
   - Server state is managed using [Tanstack React-Query](https://tanstack.com/query), which provides hooks for fetching, caching, and updating server data.
   - Example: `app/frontend/src/features/chat/context/index.tsx` uses react-query for managing chat data.

4. **Form Management:**
   - Form validation and management are handled using [Tanstack React-Form](https://tanstack.com/form).

5. **Local-First Approach:**
   - The application employs a local-first approach to ensure optimal performance and offline capabilities.
   - Dexie.js is used as the IndexedDB wrapper to handle local data storage.
   - Example: `app/frontend/src/features/chat/context/index.tsx` utilizes Dexie.js for managing chat data locally.

6. **Configuration:**
   - The Vite configuration file `app/frontend/vite.config.ts` includes plugins for React, Tanstack Router, and PWA support.

#### **Design Considerations:**
- The frontend leverages modern React features and hooks for building a responsive and dynamic user interface.
- State management and routing are efficiently handled using Tanstack libraries, ensuring that the application remains performant and maintainable.
- The local-first approach with Dexie.js ensures that the application can function smoothly even when offline, providing a seamless user experience.
- The Vite build tool provides fast and optimized builds, making the development experience smooth and efficient.