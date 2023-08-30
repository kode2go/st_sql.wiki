# Pipeline

1. First run `sync_files.sh` to get all the logs
2. Combine them `combine_200x_gpu.sh` and `combine_400x_gpu.sh`
3. Create dates list with `create_dates.py`
4. Run `gpu_logs.py`