Assuming you have some IFCB data in a folder structure along the lines of:

```
2025/
  D20250810/
    D20250810T164958_IFCB225.adc
    D20250810T164958_IFCB225.hdr
    D20250810T164958_IFCB225.roi
    D20250810T171346_IFCB225.adc
    D20250810T171346_IFCB225.hdr
    D20250810T171346_IFCB225.roi
    D20250810T173732_IFCB225.adc
blobs/
features/
  D20250810/
```

...you can extract features with a command like so:
```
$ seastar ifcb_v4_features -i 2025/D20250810/*.hdr -o features/D20250810/
```
