# Home.js
Overview

Home.js is a React component that serves as the main page of accesskite.com's web application. It handles user interactions for code submission and, optionally, password validation to access a file. The component uses React hooks for state management and conditional rendering.

Functions and States

    useState Hooks:
        code: Holds the user's input code.
        isCodeValid: Boolean to check if the entered code is valid.
        password: Holds the user's input password.
        passwordRequired: Boolean to determine if a password is required after entering the code.
        redirect: Boolean to handle redirection to another page.

    useEffect Hook:
        Purpose: Manages side effects related to the redirect state.
        Behavior: On change of redirect state, if redirect is true, it initiates a timer to redirect the user to the ./Access page after 2 seconds.
        Cleanup: Clears the timer when the component unmounts to prevent memory leaks.

    handleCodeSubmit Function:
        Description: A placeholder function for submitting the code. Currently, it has dummy logic for code validation.
        Current Behavior: Checks the code state against predefined values and updates isCodeValid and passwordRequired states accordingly. If the code matches 318278, it also triggers the redirect.
        Future Scope: Integrate with backend services for actual code validation.

    handlePasswordSubmit Function:
        Description: A placeholder function for submitting the password. Contains dummy validation logic.
        Current Behavior: Validates the password state against a predefined value and displays alerts based on the outcome.
        Future Scope: Replace with actual authentication logic and error handling.

Rendering Logic

The component renders:

    A header with a link and an upload button.
    The main content, which conditionally displays:
        A code input section if isCodeValid is false.
        A password input section if isCodeValid is true and passwordRequired is true.
        A file accessing message if isCodeValid is true and passwordRequired is false.

Notes

*    The current implementation of handleCodeSubmit and handlePasswordSubmit are placeholders. They should be connected to a backend for actual functionality in future development sprints.
*    The use of hardcoded values for validation and alerts indicates that this component is in an early stage of development.
*    Error handling and user feedback mechanisms need to be improved as part of future enhancements.

# Access.js
Overview

Access.js is a React component designed for the file download page on accesskite.com. This component allows users to select files from a list, see the total size of selected files, and initiate a download. It features a modal pop-up for confirming the download process.
States

    files: An array of objects representing the files available for download. Each object contains file details like name, sizeInBytes, and checked status.
    selectAll: A boolean state to manage the 'Select All' checkbox.
    accessNumber: A state holding an access number, presumably used for file access validation or retrieval.
    showDownloadModal: A boolean state to control the visibility of the download confirmation modal.

Event Handlers

    handleSelectAll: Toggles the checked status of all files in response to the 'Select All' checkbox.
    handleDownloadClick: Initiates the download process. If at least one file is selected, it displays the modal; otherwise, it alerts the user to select a file.
    handleCloseModal: Hides the download confirmation modal.
    handleCheck: Toggles the checked status of an individual file and updates the selectAll state.

Utility Functions

    calculateTotalSize: Calculates the total size of all selected files, converting bytes to a more readable format (KB, MB, GB).

Modal Component

    DownloadModal: A simple functional component that renders the download confirmation modal. It includes a message and a close button.

Rendering Logic

    The component renders a list of files with checkboxes for selection.
    It displays an input field for the access number and an 'Access File' button (functionality not specified in the provided code).
    The total size of the selected files is displayed.
    A 'Download' button is available. When clicked, it either shows a modal (if files are selected) or alerts the user to make a selection.
    When visible, the modal overlays the screen, preventing interaction with other elements and blurring the background for focus. It contains a message about the download and a close button.

Additional Notes

*    The modal's implementation ensures that user interaction is focused on the download confirmation, enhancing usability.
*    The CSS class blur-background applied to the .access-container div creates a blur effect on the rest of the page when the modal is active, focusing user attention on the modal.
*    The functionality for actually downloading the files is not implemented in the provided code and should be added in accordance with the backend logic.
*    The accessNumber state suggests functionality for accessing specific files, but this logic is not detailed in the provided code.

When the download button is clicked, a test file of size 0b will be downloaded to the local download and a dialog box to ensure a file was downloaded will appear. When clicking on the link `click here`, a different test file will be downloaded, and the page will be redirected to a file stored in the GCP bucket.

# Upload.js
Overview

Upload.js is a React component designed to handle file uploads with added features. It offers drag-and-drop functionality, file selection, upload settings (like max downloads, lifespan of files, and security options), and file previews with support for various file types.

### Main Features
    Drag and Drop & File Selection: Users can either drag and drop files or use a traditional file picker to upload files.

    Upload Preferences: Users can set preferences for each upload, such as the maximum number of downloads, the time until the file expires, and security options including password protection.

    File Previews: The component generates previews for image files and icons for various file types, including a default icon for unrecognized types.

    Responsive Design: Adjusts its behavior for smaller devices.

### Technical Details

    useState Hooks:
        files: An array of the files to be uploaded.
        dragActive: Tracks if the drag-and-drop action is active.
        maxDownloads, timeToLive, security, password, showPassword: Store user preferences for each upload.

    useEffect Hook: Prevents default browser behavior for drag-and-drop actions.

###     Helper Functions:
        formatBytes: Converts byte values to a readable format.
        calculateTotalSize: Totals the size of all selected files.
        deleteFile: Removes a file from the upload list.
        getFileIconURL: Determines the icon to display for each file type.
        createFileObject: Creates an object for each file with necessary details.
        formatFileName: Shortens and formats file names for display.
        extractVideoThumbnail: Creates a thumbnail for video files.

###     Event Handlers:
        handleDrag, handleDrop, handleChange: Manage file drag-and-drop and selection.

###     Dummy Functions:
        dummyUploadFiles: Placeholder for the actual upload process.

### Rendering Components

    Settings Box: A dynamic component that appears when files are selected, allowing users to set upload preferences.

    Image Modal: A modal for displaying image previews.

    File Display: Shows a list of selected files with options to delete or preview each file.

### Notes

*    The dummyUploadFiles function is a placeholder and should be replaced with actual upload logic in the future.
*    The component includes error handling for unsupported file types and provides user feedback.
*    Integration with a backend system is needed for full functionality, including file storage and handling user preferences.
*    It generates a ZIP archive containing the selected files along with metadata such as maximum downloads, time to live, and password.
*    It handles the uploading process, either locally or to a server, depending on the configuration.

# Uploaded.js
Overview

Uploaded.js is a React component part of the accesskite.com website. This component is displayed after a user uploads files, showing upload progress, generating a unique code, and offering sharing options such as copying the link or generating a QR code.
Functions and States

    useState Hooks:
        code: Stores a unique code associated with the uploaded files. Currently, it's set to a static value 318278.
        showQR: Boolean to control the visibility of the QR code.
        progress: Stores the upload progress percentage.
        uploadComplete: Boolean indicating whether the upload is complete.

    useEffect Hook:
        Purpose: Simulates upload progress.
        Behavior: Increments the progress state by 20% every second until it reaches 100%, then sets uploadComplete to true.
        Cleanup: Clears the interval to prevent memory leaks.

    Utility Functions:
        copyCodeToClipboard: Copies the unique code to the clipboard.
        copyLinkToClipboard: Constructs and copies a sharable link to the clipboard.
        toggleQRCode: Toggles the visibility of the QR code.
        getLink: Generates a link combining the website's base URL with the unique code.

Rendering Logic

The component renders:

    A header with a home link and an upload button.
    A progress bar that fills up as the upload progresses.
    A message informing the user not to reload the page during upload.
    Once the upload is complete:
        Displays the unique code for the upload.
        An option to copy the code or a sharable link.
        A button to generate a QR code linked to the upload.
        If showQR is true, displays the QR code.

Notes

*    The current implementation uses a static code for demonstration purposes. In a production environment, this should be dynamically generated based on the upload.
*    The simulated progress bar provides a visual cue of the upload status but doesn't reflect the actual upload progress. In future development, it should be linked to the real upload status.
*    The copyCodeToClipboard and copyLinkToClipboard functions use the navigator.clipboard API, which is a modern approach but may have compatibility issues with some older browsers.
*    The component's layout and user interactions are basic and could be enhanced for better user experience.
*    Integration with backend services is required to handle actual file uploads, generate unique codes, and manage uploaded content.


# DisplayModal.js
### Overview

DisplayModal.js is a React component for displaying an image modal. It's designed to show a larger or detailed view of an image when activated, typically used in gallery views or file management systems.

### Main Features

    Image Display: Showcases an enlarged version of an image passed through imageUrl.
    Close Functionality: Allows users to close the modal either by clicking a close button or pressing the "Escape" key.

### Technical Details

    Props:
        imageUrl: The URL of the image to be displayed in the modal.
        onClose: A function that is triggered to close the modal.

    useEffect Hook: Handles the "Escape" key functionality. When the "Escape" key is pressed, the onClose function is called, closing the modal.

### Rendering Components

    Modal Backdrop: A semi-transparent backdrop that covers the screen behind the modal, focusing attention on the image.
    Modal Content: Container for the displayed image and the close button.
    Image: The actual image displayed in the modal, sourced from imageUrl.
    Close Button: A button labeled "X" that, when clicked, triggers the onClose function to close the modal.

### Notes

*    The component is designed to be reusable and can be integrated into various parts of a website where image preview is needed.
*    The use of useEffect for keydown event handling ensures that the modal can be closed with keyboard interaction, enhancing accessibility.
*    The style and layout are controlled by DisplayModal.css, which should be tailored to match the website's design for seamless integration.

# NoPage.js
Overview

NoPage.js is a straightforward React component used in accesskite.com. It serves as a custom error page that is displayed when a user navigates to a URL that does not correspond to any page within the website. The primary role of this component is to inform users that they have reached a non-existent or incorrect page (commonly known as a 404 error page).
Structure

This component does not use any React hooks or state management, as it's a simple static display component.
Rendering Logic

The component renders:

    A container with a class no-page-container, providing a specific style defined in NoPage.css.
    A header (<h1>) element displaying "404", which is a standard HTTP status code for "Page Not Found".
    A paragraph (<p>) element with the text "Page not found", providing a clear, user-friendly message indicating that the requested page could not be located.

Notes

*    The simplicity of this component makes it efficient for its purpose, as it does not require dynamic content or interactivity.