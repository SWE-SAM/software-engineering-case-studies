# Animal vision prototype

An image-classification integration project using a web interface and Azure Custom Vision.

## Design
The Python Flask application accepts image uploads, sends the image to a configured vision prediction endpoint, and displays the returned classification results. This separates the web interface from the model service.

## Engineering considerations
A local prototype should validate file type and size, handle timeout and service errors, keep API credentials in environment variables, and avoid public debug deployment. Uploading an image to a cloud service also requires transparency.

This is a collaborative prototype, not a medical diagnostic system. No client or group source, user data, model assets or credentials are included.
