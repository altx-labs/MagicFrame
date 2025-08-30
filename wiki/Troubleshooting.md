# Troubleshooting

This page provides solutions for common issues you might encounter when using MagicFrame.

## Content Not Loading

### Issue: The iframe appears empty or displays an error message

**Possible causes:**

1. **X-Frame-Options restriction**: The target website may have set headers that prevent it from being displayed in an iframe.
2. **Content Security Policy (CSP)**: The target website may have CSP rules that prevent iframe embedding.
3. **HTTPS/HTTP mismatch**: If your MagicFrame is served over HTTPS, it cannot load content from HTTP URLs.
4. **Invalid URL**: The target URL might be incorrect or inaccessible.

**Solutions:**

1. **Check if the site allows framing**: Visit the target URL directly and use browser developer tools to check for `X-Frame-Options` or `Content-Security-Policy` headers.
2. **Ensure protocol match**: Make sure both MagicFrame and the target URL use the same protocol (both HTTP or both HTTPS).
3. **Verify the URL**: Check that the target URL is correct and accessible by visiting it directly.
4. **Consider alternatives**: If the site cannot be framed, consider using a server-side proxy or direct redirection instead.

```
// Check browser console for errors like:
// "Refused to display [URL] in a frame because it set 'X-Frame-Options' to 'SAMEORIGIN'"
```

## Title Not Updating

### Issue: The page title remains unchanged after the iframe loads

**Possible causes:**

1. **Same-Origin Policy**: The browser's Same-Origin Policy prevents accessing the title of cross-origin iframes.
2. **JavaScript error**: There might be an error in the JavaScript code that updates the title.
3. **iframe not fully loaded**: The onload event might not be firing correctly.

**Solutions:**

1. **Check browser console**: Look for JavaScript errors in the browser's developer console.
2. **Same-origin workaround**: If possible, serve both MagicFrame and the target content from the same origin.
3. **Verify the onload handler**: Ensure the onload event handler is correctly attached to the iframe.

```javascript
// Add debugging to check if the onload event fires:
frame.onload = function() {
  console.log('iframe loaded');
  try {
    document.title = document.getElementById('forwardFrame').contentWindow.document.title;
    console.log('Title updated to: ' + document.title);
  } catch (e) {
    console.error('Error updating title: ' + e.message);
  }
}
```

## URL Parameters Not Passing Through

### Issue: Query parameters or hash fragments are not being passed to the target URL

**Possible causes:**

1. **JavaScript error**: There might be an error in the code that constructs the URL.
2. **URL encoding issues**: Special characters in the URL might not be handled correctly.

**Solutions:**

1. **Check the constructed URL**: Add debugging to verify the URL being constructed.
2. **Ensure proper concatenation**: Make sure the URL, search parameters, and hash are being concatenated correctly.

```javascript
// Add debugging to check the constructed URL:
var constructedUrl = url + window.location.search + window.location.hash;
console.log('Constructed URL: ' + constructedUrl);
frame.src = constructedUrl;
```

## Mobile Display Issues

### Issue: The iframe doesn't display correctly on mobile devices

**Possible causes:**

1. **Viewport configuration**: The viewport might not be configured correctly for mobile devices.
2. **CSS issues**: The CSS might not be handling mobile viewports correctly.

**Solutions:**

1. **Add viewport meta tag**: Add a viewport meta tag to the `<head>` section.
2. **Update CSS**: Ensure the CSS properly handles mobile viewports.

```html
<head>
  <!-- Add this meta tag -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <!-- Rest of your head content -->
</head>
```

## Performance Issues

### Issue: The page loads slowly or causes high resource usage

**Possible causes:**

1. **Heavy target content**: The content being loaded in the iframe might be resource-intensive.
2. **Multiple redirects**: The target URL might go through multiple redirects before loading the final content.

**Solutions:**

1. **Optimize target content**: If possible, optimize the content being loaded in the iframe.
2. **Use a direct URL**: Avoid URLs that redirect multiple times before reaching the final destination.
3. **Consider lazy loading**: Implement lazy loading for the iframe if appropriate.

```javascript
// Example of lazy loading the iframe:
document.addEventListener('DOMContentLoaded', function() {
  setTimeout(function() {
    var frame = document.getElementById('forwardFrame');
    frame.src = url + window.location.search + window.location.hash;
  }, 100); // Small delay to prioritize initial page render
});
```

## Browser-Specific Issues

### Issue: MagicFrame works in some browsers but not others

**Possible causes:**

1. **Browser compatibility**: Different browsers handle iframes and cross-origin restrictions differently.
2. **Feature support**: Some JavaScript or CSS features might not be supported in all browsers.

**Solutions:**

1. **Check browser console**: Look for browser-specific errors in the developer console.
2. **Test in multiple browsers**: Test MagicFrame in different browsers to identify patterns.
3. **Use feature detection**: Implement feature detection for critical functionality.

See the [Browser Compatibility](./Browser-Compatibility.md) page for more information on browser-specific issues and solutions.

