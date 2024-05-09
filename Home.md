# Excel/CSV Upload Application Documentation

## Table of Contents

1. [Overview](#overview)
2. [User Interface](#user-interface)
3. [File Processing](#file-processing)
4. [Data Display](#data-display)
5. [Styling](#styling)
6. [Version Control](#version-control)
7. [Conclusion](#conclusion)

---

<a name="overview"></a>
## 1. Overview

The Excel / CSV Upload application is a frontend web application that enables users to upload CSV or Excel files and display their content in a table format. This documentation provides an overview of the application's features, implementation details, and evaluation criteria.

---

<a name="user-interface"></a>
## 2. User Interface

The application features a clean and user-friendly interface designed using HTML, CSS and Bootstrap. Users can easily upload CSV or Excel files using the file input, which allows them to select files from their local system. The selected files can then be submitted for processing using the file upload button. Bootstrap components ensure consistency and responsiveness across different devices and screen sizes, enhancing the user experience.

---

<a name="file-processing"></a>
## 3. File Processing

File Processing with JavaScript and FileReader API:

#### File Input Management: 
JavaScript is responsible for managing file input by listening to user interactions with the file upload button. Upon user selection, JavaScript retrieves the selected file using the input.files[0] property.

#### File Type Detection: 
JavaScript determines the type of file (CSV or Excel) based on its extension. This is achieved by extracting the file extension using a utility function like getFileExtension.

#### Parsing Excel Files with SheetJS (XLSX):
 When an Excel file is selected, JavaScript utilizes the FileReader API to read the file directly in the browser. The file content is read as a Uint8Array and processed using the SheetJS library (XLSX). SheetJS converts the Excel data into a structured JSON format, enabling further manipulation and display.

#### Parsing CSV Files with PapaParse: 
For CSV files, JavaScript employs the FileReader API to read the file content as text. The PapaParse library is utilized to parse the CSV data and convert it into a structured format that can be easily manipulated and displayed.


---

<a name="data-display"></a>
## 4. Data Display

Data Display using HTML and Dynamic Table Generation:

#### Table Creation: 
JavaScript dynamically generates an HTML table structure to display the parsed data. This is achieved by creating table elements using the Document Object Model (DOM) API.

#### Header and Row Creation:
For both CSV and Excel data, JavaScript iterates over the headers and rows of the parsed data. For each header, an element is created and appended to the table's header row. Similarly, for each row of data, an element is created, and corresponding cell data is appended based on the parsed values.

#### Table Population: 
After constructing the table structure, JavaScript appends it to the designated table container in the HTML document. This ensures that the parsed data is visually represented in a tabular format within the user interface, facilitating easy analysis and interpretation.


---

<a name="styling"></a>
## 5. Styling

CSS and Bootstrap are used to style the table and the overall page, focusing on creating a responsive and visually appealing layout. The application is designed to be visually engaging and accessible across various devices and screen sizes.

---

<a name="version-control"></a>
## 6. Version Control

Git is used for version control, allowing for the management of project changes and collaboration among team members. GitHub is utilized for hosting the repository, providing a centralized platform for code storage, collaboration, and revision tracking.

---

<a name="conclusion"></a>
## 7. Conclusion

In conclusion, the Excel Upload application provides users with a convenient and efficient way to upload and view CSV or Excel files. Through effective file processing, data display, and styling, the application delivers a seamless user experience. Leveraging version control with Git and GitHub ensures the project's integrity and facilitates collaboration among developers.
