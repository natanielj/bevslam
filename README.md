BEVSLAM Pipeline (Video → BEV Map)

This document describes how to process a short (5–10s) driving video into a Bird’s-Eye View (BEV) map using COLMAP for intrinsics, Depth-Anything v2 for metric depth, and DROID-SLAM for poses, fused into a TSDF volume.

0. Environment Setup
# Create conda env
conda create -n bevslam python=3.10 -y
conda activate bevslam

# Python deps
pip install numpy opencv-python matplotlib tqdm pyyaml imageio open3d==0.18.0

# PyTorch (adjust CUDA if needed)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

# System deps
sudo apt-get update && sudo apt-get install -y ffmpeg colmap

# Project folders
mkdir -p ~/BEVSLAM/{frames/images,depths,poses,out}
cd ~/BEVSLAM

1. Extract Frames From Video
# Example: 15 FPS extraction
ffmpeg -i vids/hazard0.mp4 -vf fps=15 -qscale:v 2 frames/images/%06d.jpg

2. COLMAP Auto-Calibration
2.1 Feature Extraction
mkdir -p hazard0/db hazard0/sparse hazard0/undistorted

colmap feature_extractor \
  --database_path hazard0/db/database.db \
  --image_path frames/images \
  --ImageReader.camera_model OPENCV \
  --ImageReader.single_camera 1 \
  --SiftExtraction.use_gpu 1 \
  --SiftExtraction.max_image_size 2000

2.2 Sequential Matching
colmap sequential_matcher \
  --database_path hazard0/db/database.db \
  --SiftMatching.use_gpu 1 \
  --SequentialMatching.overlap 5

2.3 Mapping (Sparse Reconstruction)
colmap mapper \
  --database_path hazard0/db/database.db \
  --image_path frames/images \
  --output_path hazard0/sparse \
  --Mapper.ba_refine_focal_length 1 \
  --Mapper.ba_refine_principal_point 1 \
  --Mapper.ba_refine_extra_params 1

2.4 Export to Text (Optional)
colmap model_converter \
  --input_path hazard0/sparse/0 \
  --output_path hazard0/sparse/0_text \
  --output_type TXT

3. Undistort Images (Get PINHOLE Intrinsics)
colmap image_undistorter \
  --image_path frames/images \
  --input_path hazard0/sparse/0 \
  --output_path hazard0/undistorted \
  --output_type COLMAP


Creates:

hazard0/undistorted/
  cameras.txt        # PINHOLE fx fy cx cy
  images/            # undistorted frames
  sparse/

4. Save Intrinsics
python - << 'PY'
import yaml, pathlib
cam = pathlib.Path("hazard0/undistorted/sparse/cameras.txt")
line = next(l for l in cam.read_text().splitlines() if l.strip() and not l.startswith("#"))
_, model, W, H, *p = line.split()
fx, fy, cx, cy = map(float, p[:4])
intr = {"width": int(W), "height": int(H), "fx": fx, "fy": fy, "cx": cx, "cy": cy}
pathlib.Path("intrinsics.yaml").write_text(yaml.safe_dump(intr, sort_keys=False))
print("Wrote intrinsics.yaml:", intr)
PY

5. Depth Prediction (Depth-Anything v2)

Clone Depth-Anything v2:

git clone https://github.com/DepthAnything/Depth-Anything-V2.git
cd Depth-Anything-V2
pip install -r requirements.txt


Run inference:

python run.py \
  --encoder vitl \
  --image_path ../hazard0/undistorted/images \
  --output_path ../depths \
  --save_numpy --pred_only


This saves depth maps in depths/ aligned with your frames.

6. Pose Estimation (DROID-SLAM)

Clone & install:

git clone https://github.com/princeton-vl/DROID-SLAM.git
cd DROID-SLAM
pip install -r requirements.txt


Run:

python demo.py \
  --imagedir ../hazard0/undistorted/images \
  --calib ../intrinsics.yaml \
  --save_traj ../poses/traj.txt \
  --save_depth ../poses/droid_depths


Convert trajectory to per-frame 4×4 poses:

python tools/traj_to_matrices.py \
  --traj ../poses/traj.txt \
  --out ../poses

7. Fuse Depth + Poses → BEV

Use the provided fusion script:

python fuse_to_bev.py


This outputs:

out/bev_occupancy.png
out/bev_height.png

8. Sanity Checks

intrinsics.yaml has sensible fx, fy, cx, cy.

Depth maps: near things = small meters.

Poses: smooth arc/line, no jumps.

BEV maps show road free space, obstacles as occupied.

9. Folder Structure
BEVSLAM/
├── frames/images/         # extracted frames
├── hazard0/
│   ├── db/
│   ├── sparse/0/          # COLMAP sparse reconstruction
│   ├── sparse/0_text/     # text export
│   ├── undistorted/
│   │   ├── images/        # undistorted frames
│   │   └── sparse/cameras.txt
├── depths/                # metric depth maps
├── poses/                 # trajectory & matrices
├── out/                   # BEV outputs
├── intrinsics.yaml
└── fuse_to_bev.py
