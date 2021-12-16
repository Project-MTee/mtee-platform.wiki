For performance issues with any components that run neural models (translationw worker, domain detection worker,
grammatical error correction worker) may be related to the number of threads.

The aforementioned components use PyTorch. By default, PyTorch will try to utilize all CPU cores to 100% and run as many
threads as there are cores. This can cause major computational overhead if the worker is deployed on large nodes. The
**number of threads used should be limited** using the `MKL_NUM_THREADS` environment variable or the `docker run`
flag `--cpuset-cpus`.

Limiting CPU usage by docker configuration which only limits CPU shares is not sufficient (e.g. `docker run` flag
`--cpus` or the CPU limit in K8s, unless the non-default
[static CPU Manager policy](https://kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/) is used). For
example, on a node with 128 cores, setting the CPU limit at `16.0` results in 128 parallel threads running with each one
utilizing only 1/8 of each core's computational potential. This amplifies the effect of multithreading overhead and can
result in inference speeds up to 20x slower than expected.

The optimal value for the number of threads should be finetuned for the deployment infrastructure. For more information,
please refer to
[PyTorch documentation](https://pytorch.org/docs/stable/notes/cpu_threading_torchscript_inference.html).
