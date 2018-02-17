Welcome to the bap-plugins wiki!

## Saluki

For the resources related to Saluki, access the VM image [here](https://cmu.box.com/s/xcy00f2dewbc7v98h2rusua4v2b6zwg2).

You'll need to download all the split parts, then cat them into a `vdi` image:

`cat saluki-aa saluki-ab saluki-ac saluki-ad > saluki.vdi`

You should now be able to add `saluki.vdi` in Virtual Box as an existing image. The user/password is `vagrant/vagrant`.