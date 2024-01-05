# clone only a specific subdirectory from a GitHub repository
To clone only a specific subdirectory from a GitHub repository using the command line, you can utilize the --depth=1 flag along with git sparse-checkout. Here's a step-by-step guide:


### Method 1: Using Sparse Checkout

1. **Clone the Repository**:
   Clone the repository without checking out any files initially.

    ```bash
    git clone --no-checkout --depth=1 <repository_url>
    ```

2. **Enter the Directory**:
   Move into the newly cloned repository.

    ```bash
    cd <repository_name>
    ```

3. **Enable Sparse Checkout**:
   Enable sparse checkout mode.

    ```bash
    git sparse-checkout init
    ```

4. **Specify the Subdirectory**:
   Specify the subdirectory you want to clone.

    ```bash
    git sparse-checkout set <subdirectory_path>
    ```

5. **Fetch the Files**:
   Fetch the files from the remote repository.

    ```bash
    git pull origin main
    ```
   (Replace `main` with your branch name if it's different.)
