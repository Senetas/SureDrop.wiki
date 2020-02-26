# February 2020 (version 2.10.0)

## Version Information

This is a minor version upgrade which was published as a dot-zero only because it involves a database schema change. All version information and release deliverables are same as the previous [2.9.0](https://github.com/Senetas/SureDrop/wiki/Release-Notes-2.9.0).

## Feature requests / enhancements implemented

### File upload speed 
We have improved the file upload speed by a factor of two! This was done by re-engineering the way uploads were processed in the backend. 

### Upload chunk size
We have also re-optimised the file upload chunk size based on our performance tests. 
|File size | Chunk size |
|:--------:|:----------:|
| Greater than 10 MB but less than or equal to 1 GB|10 MB|
| Greater than 1 GB but less than or equal to 10 GB|100 MB|
| Greater than 10 GB|500 MB|
