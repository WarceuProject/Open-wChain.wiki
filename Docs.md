# Installation

Installation guide based on the branches available in this repository.
Use branches based on development or production needs.

---

## Branch List

| Branch | Description | Status |
|----------------------|------------------------------------|------------------------------------|
| **python-core** | Early prototype, random structure | Deprecated |
| **python-core-v1** | Modular refactoring, initial documentation, CLI, RPC | Development (Ongoing) |
| **master** | Stable version / production release | Production (Not ready) |

---

## Installation per Branch

### 1. **python-core** (Initial Prototype)
> Note: Deprecated - No longer used!

```bash
git clone -b python-core --single-branch https://github.com/WarceuProject/Open-wChain.git
cd Open-wChain
python3 -m venv venv
source venv/bin/activate
pip install -r requirements. txt

```


### 2. python-core-v1 (Modular Refactor + CLI + RPC)
```bash
git clone -b python-core-v1 --single-branch https://github.com/WarceuProject/Open-wChain.git
cd Open-wChain
python3 -m venv venv
source venv/bin/activate
pip install -r requirements. txt
```

### 3. master (Stable / Production)
> Note: This branch is not ready to be used for production.

```bash
git clone -b master --single-branch https://github.com/WarceuProject/Open-wChain.git
cd Open-wChain
python3 -m venv venv
source venv/bin/activate
pip install -r requirements. txt