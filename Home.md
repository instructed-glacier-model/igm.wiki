# Before to start

- If you don't know anything about glacier evolution modeling, you may watch first this [video](https://youtu.be/eJNIr_0zOyk), which gives some basics. 

- IGM requires **basic knowledges in Python** (especially for installing the correct environement with the rights libraries), and to be a bit familiar with geographic information files (NetCDF or TIF). 

- **OS:** IGM was developed in a Linux environment but should be working on any system. At the time of writing, IGM worked well on Linux and Windows OS, but issues were reported for the installation of TensorFlow on mac OS.

- **Disclaimer:** IGM is based on the implmentations of empircal physical laws, with a certain amount of approximations. Make sure to interpret the results with care, and some parameter exploration.

# How to start

- Running IGM consists of runing a short script `python igm-run.py` that relies in the IGM python package, the documentation helps you to i) understand the parameters ii) set-up your model by listing the module you need iii) custumizing your own module for your application.

- Running IGM examples is very helpfull for starting. If you are unfamiliar with python, I can do that with online [Colab](https://colab.research.google.com/github/jouvetg/igm2/) notebooks. Otherwise, I recommend first [installing](https://github.com/jouvetg/igm2/wiki/1.-Installation) an igm python environment on your system and starting with [examples](https://github.com/jouvetg/igm2/wiki/6.-Examples). Then, you may explore step-by-step the [IGM workflow](https://github.com/jouvetg/igm2/wiki/2.-Runing-IGM), before looking at individual IGM [modules](https://github.com/jouvetg/igm2/wiki/3.-Modules-documentation) and going further by [developping](https://github.com/jouvetg/igm2/wiki/4.-User%E2%80%90defined-module) your own IGM modules.




