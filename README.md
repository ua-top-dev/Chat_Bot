# Chatbot Integration System

A complete chatbot system built with React frontend and Node.js backend that can be easily integrated into any website. Features dual-mode operation (Sales/Support), email verification with OTP, whitelist management, and ChatGPT API integration.

## Features

- 🚀 **Dual Mode Support**: Sales and Support modes with different AI personalities
- 🔒 **Secure Access Control**: Email verification with OTP and whitelist management
- 💬 **Real-time Chat**: AI-powered responses using ChatGPT API
- 📱 **Responsive Design**: Works perfectly on all devices
- 🔧 **Easy Integration**: One line of code to add to any website
- 🎨 **Modern UI**: Beautiful, intuitive interface with smooth animations

## Architecture

- **Frontend**: React.js with styled-components
- **Backend**: Node.js with Express
- **AI**: OpenAI ChatGPT API integration
- **Authentication**: JWT tokens with OTP verification
- **Email**: Nodemailer for OTP delivery
- **Storage**: In-memory OTP storage (can be upgraded to Redis/DB)

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- OpenAI API key
- Email service credentials (Gmail, SendGrid, etc.)

## Installation

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd chatbot-integration
```

### 2. Install dependencies
```bash
npm run install-all
```

### 3. Environment Configuration
Copy the environment file and configure your settings:
```bash
cp env.example .env
```

Edit `.env` with your configuration:
```env
# Server Configuration
PORT=5000
NODE_ENV=development

# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_MODEL=gpt-3.5-turbo

# Email Configuration (Gmail example)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password_here

# JWT Secret
JWT_SECRET=your_jwt_secret_key_here

# Rate Limiting
MAX_OTP_ATTEMPTS=5
OTP_COOLDOWN_MINUTES=5
```

### 4. Create Whitelist
Create a `data/whitelist.csv` file with allowed email addresses:
```csv
email
user1@example.com
user2@example.com
support@yourcompany.com
```

### 5. Start the application
```bash
# Development mode
npm run dev

# Production mode
npm start
```

The backend will run on `http://localhost:5000`

### 6. Build and serve frontend
```bash
# Build React app
npm run build

# The built files will be served by the backend
```

## Usage

### Integration into Websites

To integrate the chatbot into any website, simply add this script tag:

```html
<script src="http://your-server.com/integration.js"></script>
```

The chatbot will automatically appear as a floating widget in the bottom-right corner.

### API Endpoints

#### Authentication
- `POST /api/auth/verify-email` - Send OTP to email
- `POST /api/auth/verify-otp` - Verify OTP and get token
- `GET /api/auth/user` - Get user info (requires token)

#### Chat
- `POST /api/chat/message` - Send message to ChatGPT
- `GET /api/chat/history` - Get chat history (future feature)

#### Email
- `POST /api/email/check-whitelist` - Check if email is whitelisted

### User Flow

1. **Mode Selection**: User chooses between Sales or Support mode
2. **Sales Mode**: Direct access to chat
3. **Support Mode**: 
   - Email verification required
   - OTP sent to verified email
   - Max 5 OTP attempts
   - 5-minute cooldown after failed attempts
4. **Chat**: AI-powered conversation with mode-specific context

## Customization

### Styling
The chatbot uses styled-components. Modify the styles in `frontend/src/ChatbotWidget.js` to match your brand.

### AI Personality
Customize the AI responses by modifying the system prompts in `routes/chat.js`:

```javascript
if (mode === 'sales') {
  systemPrompt = "You are a sales assistant. Help users with product information, pricing, and sales inquiries. Be friendly and persuasive.";
} else if (mode === 'support') {
  systemPrompt = "You are a customer support assistant. Help users with technical issues, account problems, and general support questions. Be patient and helpful.";
}
```

### Email Templates
Customize OTP email templates in `services/emailService.js`.

## Security Features

- **Rate Limiting**: Prevents abuse with configurable limits
- **JWT Authentication**: Secure token-based authentication
- **Email Verification**: OTP-based verification for support mode
- **Whitelist Management**: Control access to support features
- **Input Validation**: Server-side validation of all inputs
- **CORS Protection**: Configurable cross-origin resource sharing

## Production Deployment

### Environment Variables
- Set `NODE_ENV=production`
- Use strong, unique `JWT_SECRET`
- Configure production email service
- Set appropriate rate limits

### Database Integration
For production, consider replacing in-memory storage with:
- Redis for OTP storage
- PostgreSQL/MySQL for user management
- MongoDB for chat history

### Scaling
- Use PM2 or similar process manager
- Implement load balancing
- Add monitoring and logging
- Consider containerization with Docker

## Troubleshooting

### Common Issues

1. **Email not sending**
   - Check email service credentials
   - Verify SMTP settings
   - Check firewall/network restrictions

2. **OpenAI API errors**
   - Verify API key is correct
   - Check API quota and billing
   - Ensure model name is correct

3. **OTP verification failing**
   - Check whitelist CSV format
   - Verify email addresses are correct
   - Check server logs for errors

4. **CORS issues**
   - Configure CORS settings in `server.js`
   - Ensure frontend URL is allowed

### Logs
Check server console for detailed error messages and API responses.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

## Roadmap

- [ ] Database integration for persistent storage
- [ ] User management dashboard
- [ ] Analytics and reporting
- [ ] Multi-language support
- [ ] Advanced AI models integration
- [ ] Mobile app companion
- [ ] API rate limiting dashboard
- [ ] Webhook support for external integrations 