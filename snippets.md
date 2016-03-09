Short snippets or how-to's:

## Handling data
### Two!Ears data to HDF5 format

matlab commands:

    addpath('~/src/caffe_sandbox/datasets/twoears/'); % for calling twoears2hdf5()
    % format train set
    fpath_src = './train/dataStoreUni.mat';
    dir_dst = '~/data/twoears/' % directory must exist
    twoears2hdf5(fpath_src, dir_dst);
    % same for test set
    fpath_src = './test/dataStoreUni.mat';;
    dir_dst = '~/data/twoears/' % directory must exist, can be same location as test set
    twoears2hdf5(fpath_src, dir_dst);