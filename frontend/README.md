# College Analytics Dashboard

A modern, responsive web dashboard for analyzing college placement data with interactive charts and metrics.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Interactive Charts**: 
  - Line chart showing 5-year placement trends
  - Doughnut chart displaying branch-wise placement rates
- **Real-time Metrics**: Key performance indicators with year-over-year comparisons
- **Advanced Filters**: Filter data by college, branch, and academic year
- **Modern UI**: Clean, professional interface using Tailwind CSS
- **Animations**: Smooth transitions and hover effects for better user experience

## File Structure

```
frontend/
├── college-analytics.html    # Main dashboard HTML file
├── dashboard-styles.css      # Custom CSS styles and animations
└── README.md                # Documentation
```

## Technologies Used

- **HTML5**: Semantic markup and structure
- **Tailwind CSS**: Utility-first CSS framework for responsive design
- **Chart.js**: Interactive charts and data visualization
- **Font Awesome**: Icons and visual elements
- **Vanilla JavaScript**: Interactive functionality and animations

## Getting Started

1. **Open the Dashboard**:
   - Simply open `college-analytics.html` in your web browser
   - No server setup required for basic functionality

2. **Using the Filters**:
   - Select a college from the dropdown
   - Choose a branch/department
   - Pick an academic year
   - Click "Analyze" to simulate data loading

3. **Navigation**:
   - Use the top navigation to switch between different sections
   - Click on tabs to view different analytics views
   - Toggle "Compare Mode" for comparative analysis

## Key Components

### Navigation Header
- PlacementPro branding
- Navigation links to different sections
- Current active section highlighting

### Analytics Filters
- College selection dropdown
- Branch selection dropdown  
- Academic year picker
- Analyze button with loading animation
- Compare mode toggle
- Export report functionality

### Metrics Cards
- **Average CTC**: Shows average salary package
- **Placement Rate**: Overall placement percentage
- **Students Placed**: Total number of placed students
- **Top Package**: Highest salary offered

### Interactive Charts
- **Placement Trends**: 5-year trend analysis with smooth line chart
- **Branch-wise Data**: Doughnut chart showing placement rates by engineering branch

## Customization

### Colors
The dashboard uses a custom color palette defined in Tailwind config:
- Primary Blue: `#4F9CF9`
- Secondary Blue: `#6366f1`
- Text Dark: `#1e293b`
- Text Gray: `#64748b`

### Data
To connect with real data:
1. Replace the sample data in the chart initialization functions
2. Update the metric values in the HTML or via JavaScript
3. Implement API calls in the `analyzeBtn` event listener

### Styling
Custom styles are defined in `dashboard-styles.css`:
- Card hover effects
- Loading animations
- Responsive breakpoints
- Print styles

## Browser Compatibility

- **Chrome**: Fully supported
- **Firefox**: Fully supported  
- **Safari**: Fully supported
- **Edge**: Fully supported
- **Mobile browsers**: Responsive design works on all major mobile browsers

## Performance Features

- **Lazy loading**: Charts initialize only when needed
- **Smooth animations**: CSS transitions for better UX
- **Optimized assets**: CDN-hosted libraries for faster loading
- **Responsive images**: Scales properly on all devices

## Future Enhancements

- [ ] Add more chart types (bar, pie, scatter plots)
- [ ] Implement data export functionality (PDF, Excel)
- [ ] Add real-time data integration
- [ ] Include more advanced filtering options
- [ ] Add dark mode support
- [ ] Implement user authentication
- [ ] Add data comparison features
- [ ] Include mobile app integration

## Support

For questions or issues:
1. Check the browser console for any JavaScript errors
2. Ensure all CDN resources are loading properly
3. Verify CSS and HTML syntax if making modifications

## License

This dashboard is created for educational and demonstration purposes.
