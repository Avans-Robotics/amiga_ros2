# Recording camera video

Record the OAK-D colour image on the Orin, copy it off the robot and turn it into an mp4.

Run every command below in a terminal on the Orin itself (prompt `hcr@...`), not inside the container: over SSH from a laptop on the robot WiFi (`ssh hcr@10.95.76.50`, see [Network and remote access](network.md)), or in a terminal on a monitor connected to the Orin. The camera and the recording run in the background, so they keep going when the WiFi drops or the monitor is unplugged. That is how you record while driving: start the recording, drive with the pendant (see [Driving](driving.md)), then stop it.

The recordings end up on the Orin in `~/amiga_ros2/src/recordings`, one folder per recording. They stay there when the container is replaced.

## Before you start

Check the free disk space (column `Avail`):

```bash
df -h ~
```

Make a 10 second test recording first (steps 1 to 4) and look at its size: that tells you how much a minute of your scene takes. Expect a few hundred MB per minute.

## 1. Start the camera

Skip this if the camera already runs in a container terminal (see [Camera](camera.md)).

```bash
docker exec -d amiga-ros /ros_entrypoint.sh ros2 launch depthai_ros_driver camera.launch.py
```

Wait about 10 seconds, then check that the colour image is there:

```bash
docker exec amiga-ros /ros_entrypoint.sh ros2 topic list | grep oak/rgb
```

The list must contain `/oak/rgb/image_raw/compressed`. To watch the image while you record, open RViz as described in [Camera](camera.md#viewing-in-rviz).

## 2. Start a recording

Make one recording per crop and camera position, with a name of letters, digits and underscores, for example `lettuce_top_01`. Use each name only once. In the command, change only the name at the end of the path:

```bash
docker exec -d amiga-ros /ros_entrypoint.sh ros2 bag record -o /ros2_ws/src/amiga_ros2/recordings/lettuce_top_01 --topics /oak/rgb/image_raw/compressed
```

Check that it records: run this twice, a few seconds apart. The size must grow.

```bash
du -sh ~/amiga_ros2/src/recordings/lettuce_top_01
```

## 3. Stop the recording

```bash
docker exec amiga-ros pkill -INT -f "ros2 bag record"
```

This stops every recording that runs, so record one at a time. Wait a few seconds before you check or copy it.

## 4. Check the recording

```bash
docker exec amiga-ros /ros_entrypoint.sh ros2 bag info /ros2_ws/src/amiga_ros2/recordings/lettuce_top_01
```

Look at `Duration`, `Bag size` and the `Count` of `/oak/rgb/image_raw/compressed`: about 30 images per second of recording. To see the images, convert the recording to mp4 (step 7). Install the converter on your laptop before the session, then you can check a test recording on site.

## 5. Copy the recordings off the robot

Each recording is a folder with `metadata.yaml` and `<name>_0.mcap`. Copy the whole folder:

- With the file manager on the Orin, from `~/amiga_ros2/src/recordings` to a USB stick. A stick formatted as FAT32 cannot hold files over 4 GB: use exFAT or keep the recordings short.
- Or from a laptop on the robot WiFi:

  ```bash
  scp -r hcr@10.95.76.50:amiga_ros2/src/recordings/lettuce_top_01 .
  ```

After copying, delete a recording to free the space. The files belong to the container's root user, so delete them through the container:

```bash
docker exec amiga-ros rm -r /ros2_ws/src/amiga_ros2/recordings/lettuce_top_01
```

## 6. Stop the camera

```bash
docker exec amiga-ros pkill -INT -f camera.launch.py
```

## 7. Convert to mp4 (on a laptop)

The converter is [mcap-to-mp4](https://github.com/Tiryoh/mcap-to-mp4). It needs Python 3.10 or newer (check with `python3 --version`) and internet once, to install it. It does not need ROS.

Install it once, in its own Python environment:

```bash
python3 -m venv ~/mcap-venv
~/mcap-venv/bin/pip install mcap-to-mp4
```

Convert a recording:

```bash
~/mcap-venv/bin/mcap-to-mp4 lettuce_top_01/lettuce_top_01_0.mcap -t /oak/rgb/image_raw/compressed -o lettuce_top_01.mp4
```

On Windows the program is in `mcap-venv\Scripts\` instead of `mcap-venv/bin/`. Tested on Ubuntu with mcap-to-mp4 0.6.0; not tested on macOS or Windows.

## If something does not work

| Problem | Cause and fix |
|---|---|
| `/oak/rgb/image_raw/compressed` is missing | The camera did not start. Start it in the foreground to see the error: `docker exec -it amiga-ros /ros_entrypoint.sh ros2 launch depthai_ros_driver camera.launch.py` (stop it with Ctrl+C) |
| `du` says `No such file or directory`, or the size does not grow | The recording did not start, often because the name was already used. Run the record command without `-d` to see the error: `Output folder ... already exists` means pick a new name. Stop it with Ctrl+C |
| `Count` is much lower than 30 per second | The Orin or the network could not keep up. Check that nothing else heavy runs and try again |
