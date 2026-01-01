# Frontend Development Rules

Rules for designing and building frontend components for this project.

## Framework & Deployment
- Use **Next.js** as it works best with Vercel
- Frontend will be deployed on Vercel but should be testable locally
- Always provide users with instructions to run the UI after creation

## UX/UI Guidelines
- Ensure visual clarity and contrast (avoid white text on white backgrounds)
- Create a pleasant UX - boxes should grow to fit their contents
- Use password-style text entry for sensitive information
- Make the interface intuitive and accessible

## Integration
- Frontend must integrate with the FastAPI backend at `/api/chat`
- Handle API errors gracefully with user-friendly messages
- Test the full integration loop before considering work complete
