# CorrDiff on Derecho — Quickstart Cookbook

## Environment Setup (one-time)

```bash
# 1. Create fresh conda env with Python 3.11
conda create -p /glade/work/zarzycki/conda-envs/corrdiff python=3.11 -y
conda activate /glade/work/zarzycki/conda-envs/corrdiff

# 2. Cartopy via conda-forge (handles GEOS dependency cleanly)
conda install -c conda-forge cartopy -y

# 3. PyTorch with CUDA 12.4
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu124

# 4. earth2studio dev version + CorrDiff extras (physicsnemo, einops, etc.)
pip install -e /glade/work/zarzycki/earth2studio[corrdiff]
```

## Verify Install (login node)

```bash
module load ncarenv/24.12 cuda/12.3.2
conda activate /glade/work/zarzycki/conda-envs/corrdiff

python -c "
import torch; print('torch:', torch.__version__)
from earth2studio.models.dx import CorrDiffTaiwan; print('CorrDiffTaiwan OK')
from physicsnemo.diffusion.generate.legacy_generate import diffusion_step; print('physicsnemo OK')
"
# Expected output:
# torch: 2.6.0+cu124
# CorrDiffTaiwan OK
# physicsnemo OK
# (NVML/Warp warnings on login node are normal — no GPU present)
```

## NGC API Key (one-time)

Model weights download automatically from NVIDIA NGC on first run (~2.5 GB).
Requires a free NVIDIA developer account at ngc.nvidia.com.

1. Sign in at **ngc.nvidia.com** (create a free account if needed)
2. Click your profile icon (top right) → **Account Settings**
3. Find the **API Keys** section → **Generate Personal Key**
4. Check **NGC Catalog** permission only — leave Secrets Manager and Public Endpoint unchecked
5. Generate, copy the key (shown once), then write it to the `.env` file:

```bash
echo "NGC_API_KEY=your_key_here" > /glade/work/zarzycki/earth2studio/.env

# Verify it wrote correctly
cat /glade/work/zarzycki/earth2studio/.env
```

## Disk Space Warning

`/glade/work` and `$HOME` on Derecho fill up fast. The model cache (~2.5 GB) defaults
to `~/.cache/earth2studio/` — redirect it to scratch to avoid running out of space.

Add to `~/.bashrc` (permanent):
```bash
echo 'export EARTH2STUDIO_CACHE=/glade/derecho/scratch/zarzycki/earth2studio_cache' >> ~/.bashrc
source ~/.bashrc
```

## PBS Job Script

```bash
cat > /glade/work/zarzycki/earth2studio/run_corrdiff.pbs << 'EOF'
#!/bin/bash
#PBS -A <your_project_code>
#PBS -N corrdiff_test
#PBS -q develop
#PBS -l walltime=01:00:00
#PBS -l select=1:ncpus=4:ngpus=1:mem=32GB
#PBS -j oe
#PBS -o /glade/work/zarzycki/earth2studio/corrdiff_test.log

module load ncarenv/24.12
module load cuda/12.3.2
module load conda
conda activate /glade/work/zarzycki/conda-envs/corrdiff

# Redirect model cache away from home directory
export EARTH2STUDIO_CACHE=/glade/derecho/scratch/zarzycki/earth2studio_cache

cd /glade/work/zarzycki/earth2studio
python examples/03_downscaling/01_corrdiff_inference.py
EOF

qsub run_corrdiff.pbs
```

Output files:
- `examples/03_downscaling/outputs/corrdiff_output.nc` — CorrDiff output on ~3 km grid (`mrr`, `t2m`, `u10m`, `v10m`)
- `examples/03_downscaling/outputs/gfs_input.nc` — raw GFS input on ~0.25° grid (all 12 input variables)
- `examples/03_downscaling/outputs/04_corr_diff_prediction.jpg` — quick-look plot

The overlapping variables (`t2m`, `u10m`, `v10m`) appear in both NetCDF files, enabling
direct comparison of coarse GFS vs CorrDiff downscaled output.

## Notes

- **Queue options for GPU jobs on Derecho:**
  - `develop` → shared node, only charged for GPUs requested, 6-hour limit. Best for short test runs.
  - `preempt` → idle resources, 0.2x charge rate but exclusive (billed for all 4 GPUs/node). Good for longer cheap runs.
  - `main` → exclusive, full production, 12-hour limit.
- `module load conda` must be explicit in PBS scripts — compute nodes do not inherit
  your login shell's conda init even when `ncarenv` is loaded.
- Model weights (~684 MB zip, expands to ~2.5 GB) cache after first download; subsequent runs skip the download.
- Cache location is controlled by `EARTH2STUDIO_CACHE` (default: `~/.cache/earth2studio/`).
  Point it to scratch to avoid filling up home or work directories.
- The example runs CorrDiff Taiwan: GFS input → ~3 km downscaled output over Taiwan
  (radar reflectivity, T2m, 10m winds) for Typhoon Koinu (2023-10-04T18:00:00).

## Retroactive Fork Setup

If you cloned NVIDIA/earth2studio directly and want to push changes to your own fork:

**1. Fork on GitHub** — go to `github.com/NVIDIA/earth2studio`, click **Fork**.

**2. Update remotes locally:**
```bash
git remote set-url origin git@github.com:zarzycki/earth2studio.git
git remote add upstream git@github.com:NVIDIA/earth2studio.git
```

**3. Push your changes on a branch:**
```bash
git checkout -b derecho-corrdiff
git add COOKBOOK.md run_corrdiff.pbs examples/03_downscaling/01_corrdiff_inference.py
git commit -m "Add Derecho CorrDiff setup: cookbook, PBS script, GFS input/output NetCDF"
git push -u origin derecho-corrdiff
```

`origin` = your fork (push here); `upstream` = NVIDIA repo (pull updates from here).
To sync future upstream changes: `git fetch upstream && git merge upstream/main`.
