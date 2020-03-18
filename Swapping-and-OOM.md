- Changing swappiness (basically how likely Linux will use swap space):
  ```
  sudo sysctl vm.swappiness=10
  ```
  The range is 0 - 100, `0` means no swap, `100` means lots of swapping.
- Custom user-space OOM killer (need to figure this out)