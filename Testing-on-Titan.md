### First shell: deploy and run NGE service endpoint

```
# module load python
# module load python-virtualenv
# module load python-setuptools
# virtualenv ve.panda_nge
# source ve.panda_nge/bin/activate

(ve.panda_nge) # git clone git@github.com:radical-cybertools/radical.pilot.git
(ve.panda_nge) # git clone git@github.com:radical-cybertools/radical.utils.git
(ve.panda_nge) # git clone git@github.com:radical-cybertools/saga-python.git radical.saga

(ve.panda_nge) # cd radical.utils; git checkout rc/v0.46.3; pip install .; cd ..
(ve.panda_nge) # cd radical.saga; git checkout rc/v0.46.3; pip install .; cd ..
(ve.panda_nge) # cd radical.pilot; git checkout experiment/panda_nge; pip install .; cd ..

(ve.panda_nge) # pip install bottle
(ve.panda_nge) # export LD_PRELOAD=/lib64/librt.so.1
(ve.panda_nge) # ./bin/panda_nge_server.py
```

### Second shell: run client (this will be the panda side eventually)

```
# source ve.panda_nge/bin/activate
(ve.panda_nge) # cd radical.pilot/examples/misc
(ve.panda_nge) # ./panda_nge.py
```
