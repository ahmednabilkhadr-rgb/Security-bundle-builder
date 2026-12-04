Home Security Bundle Builder

A responsive React-based bundle builder that allows users to customize their home security system through a multi-step shopping experience.

Features

- Four-step product selection accordion.
- Dynamic product cards.
- Independent quantity tracking for product variants.
- Live order summary and price calculations.
- Synchronized quantity controls.
- LocalStorage-based system persistence.
- Responsive desktop and mobile layouts.
- Checkout confirmation interface.

Tech Stack

- React
- Vite
- JavaScript
- CSS
- LocalStorage

Getting Started

1. Clone the repository:
   
   git clone YOUR_REPOSITORY_URL

2. Navigate to the project:
   
   cd security-bundle-builder

3. Install dependencies:
   
   npm install

4. Start the development server:
   
   npm run dev

5. Open the local URL displayed in your terminal.

Production Build

npm run build

Implementation Notes

- Product information is managed through a local data source.
- The project uses client-side state management.
- LocalStorage is used to save and restore the user's configuration.
- Checkout is implemented as a prototype confirmation flow.
