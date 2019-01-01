I want to contribute to Google Tangent. But I don't want to install the many dependencies, including the huge TensorFlow package, on my iMac. So, I use Docker containers.

As a developer, I am going to install tangent into the official TensorFlow Docker image; instead, I need to be able to run unit tests with the code I am editing. I do the following steps.

1. Clone the source code and get into the directory.
 
   ```bash
   git clone https://github.com/google/tangent
   cd tangent
   ```

1. Run a Docker container that executes the TensorFlow image, while bind mounts the current directory, which contains the tangent sub-directory of the source of tangent, into the container as directory work.

   ```bash
   docker run  --rm -it -v $PWD:/work -w /work tensorflow/tensorflow:1.12.0 bash
   ```

1. Inside the container, install all dependencies.

   ```bash
   pip install -r requirements.txt
   ```

1. Inside, the container, set the environment variable `PYTHONPATH` so that we could import tangent resides in `/work/tangent`.

   ```bash
   export PYTHONPATH=/work
   ```