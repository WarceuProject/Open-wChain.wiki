# Installation

Panduan instalasi berdasarkan branch yang tersedia di repository ini.  
Gunakan branch sesuai kebutuhan pengembangan atau produksi.

---

## Branch List

| Branch              | Deskripsi                                        | Status                    |
|---------------------|--------------------------------------------------|---------------------------|
| **python-core**     | Prototype awal, struktur masih acak               | Deprecated                |
| **python-core-v1**  | Refactor modular, dokumentasi awal, CLI, RPC      | Development (On-Going)    |
| **master**          | Versi stabil / rilis produksi                     | Production (Not ready)    |

---

## Installation per Branch

### 1. **python-core** (Initial Prototype)
> Note: Deprecated - Sudah tidak digunakan !
```bash
git clone -b python-core --single-branch https://github.com/WarceuProject/Open-wChain.git
cd Open-wChain
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

```


### 2. python-core-v1 (Refactor Modular + CLI + RPC)
```bash
git clone -b python-core-v1 --single-branch https://github.com/WarceuProject/Open-wChain.git
cd Open-wChain
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. master (Stable / Production)
> Note: Branch ini belum siap digunakan untuk produksi.

```bash
git clone -b master --single-branch https://github.com/WarceuProject/Open-wChain.git
cd Open-wChain
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
