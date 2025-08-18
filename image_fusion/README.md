# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## Run with Docker

This application can be run in a Docker container, which provides a portable and consistent environment.

**Prerequisites:** Docker

1. **Build the Docker image:**

   You need to pass your Gemini API key as a build argument. Replace `your_gemini_api_key` with your actual key.

   ```bash
   docker build --build-arg GEMINI_API_KEY=your_gemini_api_key -t image-fusion .
   ```

2. **Run the Docker container:**

   Once the image is built, you can run it as a container. This command will start the container and map port 8080 on your local machine to port 80 inside the container.

   ```bash
   docker run -p 8080:80 image-fusion
   ```

3. **Access the application:**

   Open your web browser and navigate to [http://localhost:8080](http://localhost:8080).
