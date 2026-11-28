
# Linux Administration Toolkit
### A Linux Shell Scripting Project

## Project Information

**Project Title:** Linux Administration Toolkit

**Project Type:** Linux Shell Scripting

**Course Code:** SECSE002

**Project Environment:** Ubuntu Linux on Oracle VirtualBox

**Submitted By:** Teena Choudhary

**Roll Number:** 2601940036

**Submitted To:** Uzra Rahman

---

## 1. Introduction

The Linux Administration Toolkit is a menu-driven shell scripting project developed using Bash in Ubuntu Linux. It combines common Linux administration tasks in one terminal-based interface.

The toolkit helps users perform system monitoring, backup and restore, log analysis, and full system status reporting.

## 2. Objectives

- To create a menu-driven Linux administration toolkit.
- To monitor CPU, memory, and disk usage.
- To create and verify backup files.
- To analyze Linux log files.
- To identify ERROR, WARNING, and INFO messages.
- To generate a complete system status report.

## 3. Features

### Module 1: System Monitoring
- Displays CPU information.
- Shows memory usage.
- Displays disk usage.

### Module 2: Backup and Restore
- Creates backup of selected directories.
- Generates compressed .tar.gz files.
- Verifies backup archives.
- Supports restoring backup files.

### Module 3: Log Analyzer
- Reads selected log files.
- Counts total lines.
- Counts ERROR messages.
- Counts WARNING messages.
- Counts INFO messages.
- Displays error details.

### Module 4: Full Status Report
- Combines system monitoring and log analysis.
- Displays CPU, memory, disk, and log information.

## 4. Software and Tools Used

- Ubuntu Linux
- Oracle VirtualBox
- Bash Shell Scripting
- TAR
- GZIP
- GREP
- WC
- Linux Terminal Commands

## 5. Project Structure

Lab7_Capstone/

├── README.md

├── dashboard.sh

├── monitor.sh

├── backup.sh

├── log_analyzer.sh

├── backups/

├── sample_logs/

│   ├── backup.log

│   ├── empty.log

│   ├── error.log

│   └── system.log

└── test_data/

    ├── file1.txt

    └── file2.txt

## 6. How to Run the Project

Step 1: Open Ubuntu Terminal.

Step 2: Navigate to the project directory.

    cd ~/Lab7_Capstone

Step 3: Give execution permission to scripts.

    chmod +x dashboard.sh monitor.sh backup.sh log_analyzer.sh

Step 4: Run the main dashboard.

    ./dashboard.sh

Step 5: Select an option from the menu.

## 7. Dashboard Menu

1. System Monitoring
2. Run Backup
3. Analyze Logs
4. Full Status Report
5. Exit

## 8. Testing

The following tests were performed:

- System monitoring was executed successfully.
- CPU, memory, and disk information were displayed.
- Backup files were created successfully.
- Backup verification was completed.
- Backup files were extracted and restored.
- Log files were analyzed successfully.
- ERROR, WARNING, and INFO messages were counted.
- Empty log file detection was tested.

## 9. Advantages

- Easy to use.
- Saves time by combining multiple tasks.
- Simplifies Linux administration.
- Helps monitor system resources.
- Provides backup and log analysis facilities.

## 10. Limitations

- Uses a command-line interface.
- Does not provide graphical monitoring.
- Does not demonstrate automatic scheduled backups.
- Does not include remote server monitoring.

## 11. Future Enhancements

- Add automatic backup scheduling.
- Add email notifications.
- Add graphical user interface.
- Add automatic backup cleanup.
- Add advanced log monitoring.
- Add remote server monitoring.

## 12. Conclusion

The Linux Administration Toolkit is a useful Bash shell scripting project that simplifies common Linux administration tasks. It combines system monitoring, backup and restore, log analysis, and full status reporting into one menu-driven interface.

This project helped in understanding Linux commands, shell scripting, file management, backup operations, and system administration.

---

**Submitted By:** Teena Choudhary

**Roll Number:** 2601940036

**Submitted To:** Uzra Rahman
