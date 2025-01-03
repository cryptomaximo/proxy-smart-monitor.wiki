# Proxy Smart Monitor Wiki

## Home
Welcome to the Proxy Smart Monitor Wiki! This documentation provides comprehensive information about our Google Apps Script-based proxy monitoring solution. Navigate through the sections below to learn everything from basic setup to advanced configurations.

## Getting Started
### System Requirements
The Proxy Smart Monitor runs entirely within Google Apps Script and requires:
- A Google account with access to Google Apps Script
- Permissions to create and modify Google Sheets
- Access to the proxy servers you want to monitor

### Quick Start Guide
1. Create a new Google Sheet
2. Open Script Editor (Extensions > Apps Script)
3. Copy the monitorProxies.js code into the editor
4. Configure your proxy settings
5. Run the initial setup
6. Grant necessary permissions

### Basic Configuration
Your initial configuration should look like this:
```javascript
const proxies = [
  { 
    ip: "your-proxy-ip",
    port: your-port-number,
    username: "your-username",
    password: "your-password"
  }
];
const testUrl = "https://google.com";
```

## Core Features
### Proxy Monitoring
The monitoring system performs several checks on each proxy:
1. Connection establishment
2. Response time measurement
3. Error detection and logging
4. Status verification

Each check generates detailed metrics that are stored in two different sheets for comprehensive analysis.

### Automatic Logging
The system maintains two types of logs:
1. Detailed Logs:
   - Timestamp of each check
   - Individual proxy performance metrics
   - Error messages and status codes
   - Response times

2. Summary Statistics:
   - Overall system health
   - Aggregated performance metrics
   - Failure rates and trends
   - Average response times

### Scheduling System
The monitoring schedule can be customized through the `scheduleMonitoring` function:
```javascript
function scheduleMonitoring() {
  ScriptApp.newTrigger("monitorProxiesAndLogToSheet")
    .timeBased()
    .everyMinutes(15)
    .create();
}
```

## Advanced Topics
### Custom Error Handling
The system implements robust error handling to manage various failure scenarios:
- Network timeouts
- Authentication failures
- Invalid proxy configurations
- Rate limiting issues

### Performance Optimization
To maintain optimal performance:
1. Adjust monitoring frequency based on your needs
2. Clean up old logs periodically
3. Use appropriate timeout settings
4. Implement batch processing for multiple proxies

### Security Best Practices
Protect your proxy monitoring system by:
1. Storing credentials securely
2. Implementing access controls
3. Regular security audits
4. Monitoring access logs

## Troubleshooting
### Common Issues
1. Authentication Failures
   - Verify proxy credentials
   - Check for expired passwords
   - Confirm proper credential formatting

2. Connection Timeouts
   - Verify proxy server status
   - Check network connectivity
   - Adjust timeout settings

3. Permission Issues
   - Review Google Apps Script permissions
   - Verify spreadsheet access rights
   - Check proxy access permissions

### Error Messages
Common error messages and their solutions:
1. "Failed to establish connection"
   - Check proxy server status
   - Verify network connectivity
   - Confirm port settings

2. "Authentication required"
   - Verify credentials
   - Check authentication format
   - Confirm proxy requirements

## Customization Guide
### Adding Custom Metrics
To add new metrics:
1. Modify the results object in the monitoring function
2. Update sheet headers
3. Adjust summary calculations
4. Update data processing logic

### Creating Custom Reports
Customize your reporting by:
1. Adding new sheets for specific metrics
2. Creating custom visualization functions
3. Implementing data aggregation methods
4. Setting up automated exports

## API Reference
### Core Functions
`monitorProxiesAndLogToSheet()`
- Purpose: Main monitoring function
- Parameters: None
- Returns: Void
- Effects: Updates spreadsheet with latest proxy status

`scheduleMonitoring()`
- Purpose: Sets up automated monitoring
- Parameters: None
- Returns: Void
- Effects: Creates time-based trigger

### Helper Functions
The system includes several internal helper functions for:
- Data processing
- Error handling
- Logging
- Statistical calculations

## Contributing
### Development Setup
1. Fork the repository
2. Clone locally
3. Set up Google Apps Script environment
4. Make your changes
5. Test thoroughly
6. Submit pull request

### Coding Standards
Follow these guidelines:
1. Use clear, descriptive variable names
2. Comment complex logic
3. Maintain error handling
4. Update documentation

## Release Notes
### Version 1.0
- Initial release
- Basic proxy monitoring
- Automated logging
- Summary statistics
- Scheduled monitoring

## Support
### Getting Help
1. Check the troubleshooting guide
2. Review error messages
3. Check GitHub issues
4. Submit new issues with detailed information

### Community
Join our community:
1. Star the repository
2. Watch for updates
3. Participate in discussions
4. Share your improvements

Would you like me to expand on any of these sections or add additional topics to the wiki?