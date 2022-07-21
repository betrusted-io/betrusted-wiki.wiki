You can update your device by running the [Precursor Updater](https://github.com/betrusted-io/xous-core/tree/main/tools/updater/precursor_updater). 

The updater is also available as [a package on the PyPi test site](https://test.pypi.org/project/precursor-updater/0.0.1/). Please report any issues encountered installing and running the updater (this is literally the first time we've tried publishing a Python package). The package should run on Linux, Windows, and Mac. However, update performance is slow on machines with buggy USB stacks, such as M1 Macs and AMD-based PCs. If you have one of these, you can try running the update on a Raspberry Pi.

The typical invocation of the Precursor Updater is as follows:

```
python3 .\precursor_updater.py --bleeding-edge
```

This would update your device to use the latest version of Xous in the CI builds. Without `--bleeding-edge`, it will select the latest tagger release.

Once you have finished the update, you will need to reset the Precursor using a paperclip, as shown in the image below:

![Resetting a Precursor after an update](https://ci.betrusted.io/i/reset.jpg)

Only perform the reset if the update was successful. If an update fails, you can try re-running it before you punch the reset button.

## Troubleshooting

There's a very comprehensive guide on how to do updates, including manual and failsafe methods, at [Updating (Troubleshooting)](https://github.com/betrusted-io/betrusted-wiki/wiki/Updating-(Troubleshooting)). For OG devs, this is also the original landing page for Updating.

