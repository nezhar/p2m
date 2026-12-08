# p2m: Clipboard to Markdown

This project provides a simple web application that captures HTML content from the clipboard,
converts it to Markdown using the [Turndown](https://github.com/mixmark-io/turndown) library, and displays the Markdown output.

## Usage

Paste with Ctrl+V (Cmd+V) into the text area, or use the **Paste** button, and the HTML from the clipboard is inserted as Markdown at the cursor. Plain text is pasted as is. The **Copy** button puts the Markdown back on the clipboard.

The output uses GitHub Flavored Markdown (tables, strikethrough, task lists, fenced code blocks with language) and cleans up content copied from Google Docs, Word and code editors.

You can access the web application at [https://nezhar.github.io/p2m/](https://nezhar.github.io/p2m/).

Alternatively, you can run the application locally using a http server. For example, you can use the Python http server:

```sh
python3 -m http.server 8080
```

Then, open a web browser and navigate to `http://localhost:8080`.

### Usage with docker

1. **Build the Docker Image**:
   ```sh
   docker build -t p2m .
   ```

2. **Run the Docker Container**:
   ```sh
    docker run -p 8080:80 p2m
    ```

3. **Access the Web Application**:
    Open a web browser and navigate to `http://localhost:8080`.
