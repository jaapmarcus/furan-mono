# System Messages Component

A comprehensive system message and status notification component for the Tide theme, providing modern, accessible, and theme-consistent messaging throughout the application.

## Features

- **Multiple Message Types**: Success, Error, Warning, Info
- **Various Display Formats**: Alerts, Toasts, Inline messages, Status badges, Progress bars
- **Modern Design**: Matches the Tide theme aesthetic with smooth animations
- **Dark Mode Support**: Automatic theme adaptation
- **Accessibility**: ARIA labels, keyboard navigation, screen reader support
- **Responsive**: Works seamlessly on all device sizes
- **Customizable**: Flexible options for icons, sizes, and behavior

## Installation

The component is already integrated into the Tide theme. No additional installation required.

## Files

- `themes/tide-main/html/partial_system_messages.html.twig` - Main component template
- `themes/tide-main/css/system-messages.css` - Component styles
- `themes/tide-main/html/error.html.twig` - Updated error page using the component
- `themes/tide-main/html/system_messages_demo.html.twig` - Demo and documentation page

## Usage

### Basic Setup

Import the component in your template:

```twig
{% import 'partial_system_messages.html.twig' as system %}
```

### Alert Messages

Display prominent messages that can be dismissed by users.

```twig
{# Basic success alert #}
{{ system.alert('success', 'Your changes have been saved successfully!') }}

{# With title #}
{{ system.alert('error', 'There was an error processing your request.', 'Error') }}

{# Non-dismissible alert #}
{{ system.alert('info', 'This message cannot be dismissed.', 'Important', false) }}

{# Custom icon #}
{{ system.alert('warning', 'Please review your input.', 'Warning', true, '<svg>...</svg>') }}
```

**Parameters:**
- `type` (required): 'success', 'error', 'warning', 'info'
- `message` (required): The message content
- `title` (optional): Alert title
- `dismissible` (optional): Whether the alert can be dismissed (default: true)
- `icon` (optional): Custom SVG icon

### Toast Notifications

Small, temporary notifications that appear in the corner of the screen.

```twig
{# Basic toast #}
{{ system.toast('success', 'Your action was completed!') }}

{# With title #}
{{ system.toast('error', 'Something went wrong.', 'Error') }}

{# Custom icon #}
{{ system.toast('info', 'New update available', 'Information', '<svg>...</svg>') }}
```

**Parameters:**
- `type` (required): 'success', 'error', 'warning', 'info'
- `message` (required): Toast message content
- `title` (optional): Toast title
- `icon` (optional): Custom SVG icon

### Inline Messages

Small, inline status messages for form fields and UI elements.

```twig
{# Basic inline message #}
{{ system.inline('success', 'Operation completed') }}

{# Custom icon #}
{{ system.inline('error', 'Invalid input', '<svg>...</svg>') }}
```

**Parameters:**
- `type` (required): 'success', 'error', 'warning', 'info'
- `message` (required): Message content
- `icon` (optional): Custom SVG icon

### Status Badges

Small badges to indicate status or state.

```twig
{# Default size #}
{{ system.status('success', 'Active') }}

{# Small badge #}
{{ system.status('error', 'Failed', 'sm') }}

{# Large badge #}
{{ system.status('warning', 'Pending', 'lg') }}
```

**Parameters:**
- `type` (required): 'success', 'error', 'warning', 'info', 'neutral'
- `message` (required): Badge text
- `size` (optional): 'sm', 'md', 'lg' (default: 'md')

### Progress Bars

Visual progress indicators with optional messages.

```twig
{# With message #}
{{ system.progress('success', 75, 'File upload progress') }}

{# Different types #}
{{ system.progress('info', 45, 'Processing') }}
{{ system.progress('warning', 60, 'Reviewing') }}

{# Different sizes #}
{{ system.progress('success', 50, null, 'sm') }}
{{ system.progress('info', 50, null, 'lg') }}
```

**Parameters:**
- `type` (required): 'success', 'error', 'warning', 'info', 'neutral'
- `value` (required): Progress percentage (0-100)
- `message` (optional): Progress message
- `size` (optional): 'sm', 'md', 'lg' (default: 'md')

### Loading States

Loading indicators with optional messages.

```twig
{# Default size #}
{{ system.loading('Loading...') }}

{# Different sizes #}
{{ system.loading('Loading...', 'sm') }}
{{ system.loading('Loading...', 'lg') }}

{# Custom message #}
{{ system.loading('Please wait while we process your request...', 'md') }}
```

**Parameters:**
- `message` (optional): Loading message (default: 'Loading...')
- `size` (optional): 'sm', 'md', 'lg' (default: 'md')

### Empty States

Placeholder content when no data is available.

```twig
{{ system.empty_state(
    '<svg width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M14 2v6h6"/><path d="M16 13H8"/><path d="M16 17H8"/><path d="M10 9H8"/></svg>',
    'No Data Found',
    'There are no items to display at the moment.',
    'Create New',
    '/order'
) }}
```

**Parameters:**
- `icon` (required): SVG icon for the empty state
- `title` (required): Empty state title
- `message` (required): Descriptive message
- `action_text` (optional): Button text
- `action_url` (optional): Button URL

### Error Pages

Full-page error displays.

```twig
{{ system.error_page(
    '404',
    'Page Not Found',
    'The page you are looking for does not exist.',
    'Go back to home',
    '/'
) }}
```

**Parameters:**
- `code` (required): Error code (e.g., '404', '500')
- `title` (required): Error title
- `message` (required): Error description
- `action_text` (optional): Button text (default: 'Go back to home')
- `action_url` (optional): Button URL (default: '/')

## Examples

### Form Validation

```twig
{% if errors.email %}
    {{ system.inline('error', errors.email) }}
{% endif %}

{% if success %}
    {{ system.alert('success', 'Your profile has been updated successfully!') }}
{% endif %}
```

### API Response Handling

```twig
{% if api_response.status == 'success' %}
    {{ system.toast('success', api_response.message) }}
{% elseif api_response.status == 'error' %}
    {{ system.alert('error', api_response.message, 'API Error') }}
{% endif %}
```

### Dashboard Status

```twig
<div class="d-flex gap-2">
    {{ system.status('success', 'Active', 'sm') }}
    {{ system.status('warning', 'Pending', 'sm') }}
    {{ system.status('error', 'Failed', 'sm') }}
</div>
```

### File Upload Progress

```twig
{% if upload_progress > 0 %}
    {{ system.progress('info', upload_progress, 'Uploading file...') }}
{% endif %}
```

## Customization

### Custom Colors

Modify the CSS variables in `system-messages.css`:

```css
:root {
    --system-alert-border-radius: 12px;
    --system-alert-padding: 16px;
    --system-alert-transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
```

### Custom Icons

Provide custom SVG icons as the `icon` parameter:

```twig
{{ system.alert('success', 'Custom message', 'Custom', true, '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2L2 7l10 5 10-5-10-5z"/></svg>') }}
```

### Custom Animations

Modify or add animations in `system-messages.css`:

```css
@keyframes customAnimation {
    from {
        opacity: 0;
        transform: scale(0.9);
    }
    to {
        opacity: 1;
        transform: scale(1);
    }
}

.system-alert {
    animation: customAnimation 0.3s ease-out;
}
```

## Browser Support

- Chrome/Edge: Latest 2 versions
- Firefox: Latest 2 versions
- Safari: Latest 2 versions
- Mobile browsers: iOS Safari, Chrome Mobile

## Accessibility

- All components include proper ARIA roles and labels
- Keyboard navigation support
- Screen reader compatible
- High contrast mode support
- Reduced motion support for users who prefer it

## Performance

- Minimal CSS footprint (~8KB minified)
- No JavaScript dependencies for basic functionality
- Optimized animations using CSS transforms
- Lazy loading support for dynamic content

## Demo

Visit `/system_messages_demo` to see all components in action with live examples and usage code.

## License

This component is part of the Tide theme and follows the same license as FOSSBilling.

## Support

For issues or questions, please refer to the FOSSBilling community forums or GitHub repository.