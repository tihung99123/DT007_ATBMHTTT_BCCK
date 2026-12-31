1150080136 - Cuoi ki - ATBMATTTT
Lenh:  
python3.13 -m venv .venv-bench
. .venv-bench/bin/activate
python -m pip install -r requirements-test.txt
python kiem_tra.py
python docs/assets/verify_ct_snapshot.py
python -m pytest -q
python project-benchmark/run.py --runs 20 --seed 20261206 --out ket-qua-moi
python project-benchmark/demo_cases.py --out demo-moi

python project-benchmark\gui.py