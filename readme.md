# DeepStream 9.0 Python Environment Setup Guide

---

## Phase 0: Downloading the Container (The "Pull")

This command downloads the heavy-duty DeepStream 9.0 image. It is about 10GB–12GB, so it might take a few minutes depending on your internet.

```bash
docker pull nvcr.io/nvidia/deepstream:9.0-triton-multiarch
```

---

## Phase 1: Launching the Docker:

We use Docker to avoid "dependency hell." The container comes with the NVIDIA drivers and DeepStream libraries pre-configured, so we don't break your main Ubuntu OS.

**Note:**  
AI_Surveillance is the project name, yours can change if you want…..

```bash
sudo xhost +

docker run --gpus all -it --rm \
    --net=host \
    --privileged \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -e DISPLAY=$DISPLAY \
    -v /mnt/fast-storage/AI_Surveillance:/opt/nvidia/deepstream/deepstream-9.0/sources/AI_Surveillance \
    nvcr.io/nvidia/deepstream:9.0-triton-multiarch
```

### What is happening here?

- **sudo xhost +**: Allows the Docker container to "talk" to your monitor so you can see video windows.  
- **--gpus all**: Gives the container permission to use your RTX 3080.  
- **-v ...:/opt/.../AI_Surveillance**: This is a Volume Mount. It bridges your real folder on fast-storage to a folder inside the container. This is why your code doesn't delete when the container closes.  
- **nvcr.io/...**: This is the official NVIDIA image address.  

---

## Phase 2: Building the Python Bridge (pyds)

NVIDIA writes DeepStream in C++ for maximum speed. To use it with Python, we must compile "bindings" (pyds) that allow Python to talk to the C++ engine.

```bash
# 1. Move to the installation directory
cd /opt/nvidia/deepstream/deepstream-9.0/

# 2. Run the build script
bash user_deepstream_python_apps_install.sh -b
```

**Why do we do this?**  
The -b flag stands for build. It compiles the source code specifically for your hardware. This creates a specialized Virtual Environment (venv) that contains the pyds module.

---

## Phase 3: Activating the Environment

Now Deepstream stores the dependencies into a separate environment folder.  
So even after installing, the standard python3 command won't see DeepStream until you "step into" the specialized environment.

```bash
source /opt/nvidia/deepstream/deepstream-9.0/sources/deepstream_python_apps/pyds/bin/activate
```

**What is happening?**  
This changes your terminal path to point to the folder where pyds was just built. You will see (pyds) appear next to your username in the terminal.

---

## Phase 4: Writing & Running the Test

Now we verify that Python, the Bindings, and the GPU are all communicating.

**Note:**  
AI_Surveillance is the project name, yours can change if you want

```bash
# 1. Enter your project folder
cd /opt/nvidia/deepstream/deepstream-9.0/sources/AI_Surveillance

# 2. Create the test file
echo "import pyds
print('-----------------------------------------')
print('AI Surveillance System: INITIALIZED')
print('DeepStream 9.0 + RTX 3080: READY')
print('-----------------------------------------')" > main.py

# 3. Run it
python3 main.py
```

**Why this works:**  
Because of the Volume Mount in Phase 1, the main.py you just created inside the terminal will instantly appear in your folder on your Ubuntu desktop. You can now open it with a code editor like VS Code to start building your surveillance logic.

---

## Phase 5: Changing the Permissions

Because we ran the container as root (the # prompt), any file we create inside it belongs to the "Admin." When we try to edit it in VS Code on your normal Ubuntu desktop, it tells you "Permission Denied."

Open a terminal on your normal Ubuntu desktop (not inside the container) and run this command:

```bash
sudo chown -R $USER:$USER path/to/the/project/directory
```

---

## Phase 5: SAVE IT FOREVER

While that terminal is still open and the # prompt is active:

Open a second, separate terminal on your Ubuntu desktop.

Type this to find the Container ID:

```bash
docker ps
```

Run this in that same terminal where you just did docker ps:

```bash
docker commit id-of-docker ds9-ready
```

Now we can close the docker Terminal or shutdown the system No worries

Now that we have committed the image, we will never need to download from NVIDIA or run the 5-minute install script again.

---

## Phase 1: How to Restart:

```bash
sudo xhost +

docker run --gpus all -it --rm \
    --net=host \
    --privileged \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -e DISPLAY=$DISPLAY \
    -v /mnt/fast-storage/AI_Surveillance:/opt/nvidia/deepstream/deepstream-9.0/sources/AI_Surveillance \
    ds9-ready
```

---

## After Restart (Inside Container)

Once you are inside the # prompt of your new ds9-ready container, just run the activation:

```bash
source /opt/nvidia/deepstream/deepstream-9.0/sources/deepstream_python_apps/pyds/bin/activate

cd /opt/nvidia/deepstream/deepstream-9.0/sources/AI_Surveillance

python3 main.py
```