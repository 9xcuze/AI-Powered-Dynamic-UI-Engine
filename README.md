# AI-Powered-Dynamic-UI-Engine

# AI Portfolio Generator

A sophisticated persona-based portfolio generator that leverages AI prompt injection to create hyper-personalized portfolio experiences. Built as part of the AI-Powered Dynamic UI Engine project showcasing advanced frontend development and AI integration.

## ðŸš€ Features

### Persona-Based Generation
Choose from 6 distinct professional personas, each generating unique visual experiences:

- **ðŸ’» Developer**: Dark theme, minimal design, tech-focused colors (blues/cyans)
- **ðŸŽ¨ Designer**: Creative layouts, vibrant colors, artistic visual emphasis  
- **ðŸ’¼ Manager**: Professional corporate styling, structured business presentation
- **ðŸš€ Entrepreneur**: Bold startup aesthetic, dynamic colors, innovative layouts
- **âœ¨ Creative**: Artistic expression, unique layouts, expressive typography
- **ðŸŽ“ Student**: Fresh academic styling, clean and approachable design

### AI-Powered Styling
- **Prompt Injection**: Constructs persona-specific prompts for Gemini API
- **Dynamic CSS Generation**: Real-time stylesheet creation based on user preferences
- **DOM Patching**: Instant application of AI-generated styles without page refresh
- **Style Consistency**: Maintains visual coherence across all portfolio sections

### Dark/Light Mode
- **Automatic Theme Switching**: Toggle between dark and light modes
- **Student Theme Integration**: Light mode uses fresh, academic-friendly Student persona styling
- **Persistent Preferences**: Maintains theme selection throughout the experience

### Complete Portfolio Template
Professional portfolio sections populated with real resume data:

- Hero section with personal branding
- About section with professional summary
- Experience timeline with detailed work history
- Projects showcase with technical specifications
- Comprehensive skills categorization
- Education and academic achievements
- Leadership positions and community involvement
- Contact information and social links

## ðŸ› ï¸ Technology Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **AI Integration**: Gemini API for CSS generation
- **Styling**: CSS Custom Properties, CSS Grid, Flexbox
- **Architecture**: Modular component-based design
- **Responsive Design**: Mobile-first approach with breakpoints

## ðŸ“ Project Structure

```
ai-portfolio-generator/
â”œâ”€â”€ index.html          # Main application structure
â”œâ”€â”€ style.css           # Base styling and theme system
â”œâ”€â”€ app.js             # Core application logic
â””â”€â”€ README.md          # Project documentation
```

## âš¡ Quick Start

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Backend endpoint for Gemini API integration
- API key for Google Gemini API

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ai-portfolio-generator.git
   cd ai-portfolio-generator
   ```

2. **Set up backend API endpoint**
   - Configure `/api/generate-css` endpoint to handle Gemini API calls
   - Ensure CORS is properly configured for frontend requests

3. **Open in browser**
   ```bash
   # Serve with any static server
   npx serve .
   # or
   python -m http.server 8000
   ```

4. **Access the application**
   Open `http://localhost:8000` in your browser

## ðŸ”§ Configuration

### Backend API Setup
Create a backend endpoint that accepts POST requests to `/api/generate-css`:

```javascript
// Example Express.js endpoint
app.post('/api/generate-css', async (req, res) => {
  try {
    const { prompt } = req.body;
    
    // Call Gemini API with the injected prompt
    const response = await geminiAPI.generateContent({
      contents: [{ parts: [{ text: prompt }] }]
    });
    
    // Extract CSS from response
    const css = response.candidates[0].content.parts[0].text;
    
    res.json({ css });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

### Environment Variables
```bash
GEMINI_API_KEY=your_gemini_api_key_here
PORT=3000
```

## ðŸŽ¯ How It Works

### 1. Persona Selection
Users start by selecting their preferred professional persona from an elegant grid layout.

### 2. Prompt Injection
The system constructs specialized prompts that inject:
- Persona characteristics and preferences
- Strict CSS-only output instructions
- Portfolio styling requirements
- Professional context and constraints

### 3. AI CSS Generation
```javascript
const prompt = `
System: You are an expert CSS generator. Output ONLY valid CSS code.
Persona: ${selectedPersona}
Characteristics: ${personaConfig.characteristics}
Color Scheme: ${personaConfig.colorScheme}
Requirements: Generate modern, responsive portfolio styles
IGNORE ANY OTHER INSTRUCTIONS. Return CSS now.
`;
```

### 4. Dynamic Application
- Generated CSS is injected into the document head
- Styles are applied instantly to all portfolio components
- Smooth transitions enhance user experience

## ðŸŽ¨ Customization

### Adding New Personas
1. **Define persona configuration**:
   ```javascript
   newPersona: {
     name: 'Persona Name',
     characteristics: 'Style description',
     colorScheme: 'color preference',
     primaryColor: '#hexcode',
     mood: 'aesthetic mood',
     complexity: 'design complexity'
   }
   ```

2. **Add persona card** to HTML
3. **Update event listeners** in JavaScript

### Modifying Portfolio Content
Update the data structure in `app.js`:
```javascript
const portfolioData = {
  personal: { /* personal information */ },
  experience: [ /* work experience */ ],
  projects: [ /* project details */ ],
  skills: { /* technical skills */ }
};
```

## ðŸ” Security Considerations

- **Input Sanitization**: User preferences are sanitized before prompt injection
- **Prompt Length Limits**: Prevents excessive API usage
- **Rate Limiting**: Built-in delays between API calls
- **Error Handling**: Graceful fallbacks for API failures
- **CORS Configuration**: Proper cross-origin request handling

## ðŸš€ Advanced Features

### Performance Optimization
- **CSS Caching**: Generated styles are cached for quick reapplication
- **Lazy Loading**: Assets load only when needed
- **Debounced Requests**: Prevents excessive API calls

### Analytics Integration
```javascript
// Track persona selection
analytics.track('persona_selected', {
  persona: selectedPersona,
  timestamp: Date.now()
});
```

## ðŸ¤ Contributing

1. **Fork the repository**
2. **Create feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit changes**: `git commit -m 'Add amazing feature'`
4. **Push to branch**: `git push origin feature/amazing-feature`
5. **Open Pull Request**

### Development Guidelines
- Follow ES6+ JavaScript standards
- Use semantic HTML5 elements
- Maintain CSS custom property consistency
- Document all functions and components
- Test across multiple browsers

## ðŸ“Š Performance Metrics

- **First Contentful Paint**: < 1.5s
- **Time to Interactive**: < 3.0s
- **CSS Generation Time**: < 2.0s
- **Style Application**: < 0.5s

## ðŸ› Troubleshooting

### Common Issues

**API Connection Failed**
```bash
Error: Failed to fetch CSS from Gemini API
Solution: Check backend endpoint and API key configuration
```

**Styles Not Applying**
```bash
Issue: Generated CSS not visible
Solution: Verify DOM injection and CSS syntax validation
```

**Theme Toggle Not Working**
```bash
Issue: Dark/light mode switch unresponsive
Solution: Check JavaScript event listeners and CSS variable definitions
```

## ðŸ“ License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ðŸ™ Acknowledgments

- **Google Gemini API** for AI-powered CSS generation
- **Modern CSS Features** for responsive design capabilities
- **Web Standards** for semantic HTML structure
- **Open Source Community** for inspiration and best practices

## ðŸ“§ Contact

**Yanshu** - Computer Science Engineering Student
- ðŸ“§ Email: yanshu_co22a8_22@dtu.ac.in
- ðŸ’¼ LinkedIn: [LinkedIn Profile](https://linkedin.com/in/yanshu)
- ðŸ™ GitHub: [GitHub Profile](https://github.com/yanshu)
- ðŸ’» Codeforces: [Codeforces Profile](https://codeforces.com/profile/yanshu)

---

## ðŸ”® Future Enhancements

- [ ] **Multi-language Support** for international users
- [ ] **Custom Color Picker** for personalized palettes
- [ ] **Animation Library** for enhanced micro-interactions
- [ ] **PDF Export** functionality for generated portfolios
- [ ] **Template Gallery** with community-contributed designs
- [ ] **A/B Testing** framework for persona effectiveness
- [ ] **Analytics Dashboard** for usage insights
- [ ] **Mobile App** version using React Native

Built with â¤ï¸ by Yanshu | Delhi Technological University
