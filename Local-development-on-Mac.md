# Local development on Mac

Since https://github.com/zhangstevenunity/PTOAS/pull/143 and https://github.com/huawei-csl/PTOAS/releases/tag/20260228, can test the non-NPU part of pto-dsl on Mac natively


```bash
setopt interactive_comments

# === setup Python env ===
brew install uv  # https://brew.sh/
uv python install 3.11
uv python update-shell

cd repo_root
uv venv --python 3.11  # creates project-wise local `.venv` directory
source .venv/bin/activate
which python  # in local dir
python --version  # shows 3.11

# === common settings ===
RELEASE_REPO=huawei-csl/PTOAS
RELEASE_TAG=20260228
WHEEL_NAME=ptoas-0.1.1-cp311-cp311-macosx_26_0_arm64.whl
CLI_TAR_NAME=ptoas-bin-macos-aarch64.tar.gz
# CLI_TAR_NAME=ptoas-bin-macos-x86_64.tar.gz  # pick one

# === download and test CLI
cd installers_pto
wget https://github.com/${RELEASE_REPO}/releases/download/${RELEASE_TAG}/${CLI_TAR_NAME}
CLI_DIR=$(pwd)/ptoas-cli
mkdir -p $CLI_DIR && tar zxf ./${CLI_TAR_NAME} -C $CLI_DIR
chmod +x $CLI_DIR/bin/ptoas
export PATH=$CLI_DIR/bin:$PATH
export DYLD_LIBRARY_PATH=$CLI_DIR/lib:$DYLD_LIBRARY_PATH

which ptoas
DYLD_PRINT_LIBRARIES=1 ptoas --version  # warm-up dependencies

# === download and install wheel ===
wget https://github.com/${RELEASE_REPO}/releases/download/${RELEASE_TAG}/${WHEEL_NAME}
uv pip install ./${WHEEL_NAME} 
DYLD_PRINT_LIBRARIES=1 python -c "from mlir.dialects import pto"  # warm-up dependencies

# install this package
cd repo_root
uv pip install -e ./ptodsl
```
