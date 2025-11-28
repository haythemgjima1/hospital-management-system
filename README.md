# Hospital Management System

A comprehensive C# Windows Forms desktop application for managing hospital operations, including employee management, patient records, and administrative functions.

## 🎯 Features

### Employee Management
- **Add Employees**: Register new hospital staff members
- **View Employees**: Browse all employee records
- **Update Information**: Modify employee details
- **Role Management**: Assign and manage staff roles
- **Department Assignment**: Organize employees by department

### Patient Management
- **Patient Registration**: Add new patient records
- **Medical History**: Track patient medical information
- **Appointment Scheduling**: Manage patient appointments
- **Patient Records**: View and update patient information
- **Search Functionality**: Quick patient lookup

### Administrative Features
- **Menu System**: Intuitive navigation interface
- **User Controls**: Modular UI components
- **Database Integration**: Persistent data storage
- **Reports**: Generate administrative reports
- **Data Management**: Import/export capabilities

## 🛠️ Technology Stack

- **Language**: C#
- **Framework**: .NET Framework
- **UI**: Windows Forms
- **Database**: SQL Server / SQLite
- **Architecture**: Layered Architecture
- **IDE**: Visual Studio

## 📁 Project Structure

```
Hospital_Management/
├── McLaughingHospital/
│   ├── Form1.cs                  # Main form
│   ├── MainMenu.cs               # Menu interface
│   ├── UCEmployees.cs            # Employee user control
│   ├── UCPatients.cs             # Patient user control
│   ├── UCMenu.cs                 # Menu user control
│   ├── Properties/
│   │   ├── AssemblyInfo.cs
│   │   ├── Resources.Designer.cs
│   │   └── Settings.Designer.cs
│   ├── bin/                      # Compiled binaries
│   └── obj/                      # Build objects
└── Database/                     # Database files
```

## 🚀 Installation

### Prerequisites
- Windows OS (Windows 7 or later)
- .NET Framework 4.5 or higher
- Visual Studio 2017 or later (for development)
- SQL Server or SQLite (for database)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/haythemgjima1/hospital-management-system.git
   cd hospital-management-system
   ```

2. **Open in Visual Studio**
   - Launch Visual Studio
   - Open the solution file (`.sln`)
   - Restore NuGet packages if prompted

3. **Configure Database**
   - Update connection string in `App.config`
   - Run database initialization scripts
   - Ensure database server is running

4. **Build the Project**
   - Build → Build Solution (Ctrl+Shift+B)
   - Resolve any dependencies

5. **Run the Application**
   - Press F5 or click Start
   - The main menu will appear

## 💻 Usage

### Getting Started

1. **Launch Application**
   - Run the executable from `bin/Debug` or `bin/Release`
   - Main menu will be displayed

2. **Navigate Modules**
   - Use the menu system to access different modules
   - Click on module buttons to switch views

### Employee Management

1. **Adding an Employee**
   - Navigate to Employee Management
   - Click "Add Employee"
   - Fill in employee details:
     - Name
     - Employee ID
     - Department
     - Role
     - Contact information
   - Click "Save"

2. **Viewing Employees**
   - Navigate to Employee List
   - Browse all registered employees
   - Use search to find specific employees
   - Sort by department or role

3. **Updating Employee Information**
   - Select employee from list
   - Click "Edit"
   - Modify information
   - Save changes

### Patient Management

1. **Registering a Patient**
   - Navigate to Patient Registration
   - Enter patient details:
     - Name
     - Patient ID
     - Date of Birth
     - Contact information
     - Medical history
   - Click "Register"

2. **Managing Patient Records**
   - Search for patient
   - View medical history
   - Update information
   - Schedule appointments

### Administrative Functions

1. **Menu Navigation**
   - Use main menu for module access
   - Quick access buttons for common tasks
   - Breadcrumb navigation

2. **Reports**
   - Generate employee reports
   - Patient statistics
   - Department summaries
   - Export to PDF/Excel

## 🏗️ Architecture

### Layered Architecture
- **Presentation Layer**: Windows Forms UI
- **Business Logic Layer**: Core functionality
- **Data Access Layer**: Database operations
- **Database Layer**: SQL Server/SQLite

### Key Components

#### User Controls
- **UCEmployees**: Employee management interface
- **UCPatients**: Patient management interface
- **UCMenu**: Navigation menu

#### Forms
- **Form1**: Main application form
- **MainMenu**: Primary navigation

## 🔧 Configuration

### Database Connection

Update `App.config` with your database connection string:

```xml
<connectionStrings>
  <add name="HospitalDB" 
       connectionString="Data Source=localhost;Initial Catalog=HospitalDB;Integrated Security=True" 
       providerName="System.Data.SqlClient" />
</connectionStrings>
```

### Application Settings
- Configure in `Settings.Designer.cs`
- Adjust UI themes and preferences
- Set default values

## 🔒 Security

- User authentication (if implemented)
- Role-based access control
- Data encryption for sensitive information
- Audit logging

## 📊 Database Schema

### Main Tables
- **Employees**: Staff information
- **Patients**: Patient records
- **Departments**: Hospital departments
- **Appointments**: Scheduled appointments
- **Medical_Records**: Patient medical history

## 🐛 Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Verify connection string
   - Ensure database server is running
   - Check firewall settings

2. **Missing Dependencies**
   - Restore NuGet packages
   - Rebuild solution

3. **UI Not Displaying**
   - Check .NET Framework version
   - Verify Windows Forms components

## 📝 License

This project is available for educational purposes.

## 👨‍💻 Author

**Haythem Gjima**
- GitHub: [@haythemgjima1](https://github.com/haythemgjima1)
- Email: haythemgjima5@gmail.com

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 🔮 Future Enhancements

- [ ] Web-based interface
- [ ] Mobile app integration
- [ ] Advanced reporting
- [ ] Billing system
- [ ] Inventory management
- [ ] Pharmacy integration

---

**Note**: This is a desktop application designed for Windows environments. Ensure proper database backup procedures are in place before deployment.
