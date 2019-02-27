# Commands

| command         | target                            |value                          | description                  | 
| ----------------|-----------------------------------|-------------------------------|------------------------------|
| Open            | path/to/imageToTest.png           |                               | open an image file           |
| close           |                                   |                               | close the actual image, will throw an error if no image was loaded before       |
| compareTo       | path/to/referenceImmage.png       | path/to/difference.png        | compares an image and write a difference file if differences were detected, will throw an error if no image was loaded before |
| verifyNoAlpha   |                                   |                               | verify that no alpha channel is available, shows count of channels in log, will throw an error if no image was loaded before |