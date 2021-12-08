Welcome to the deeplearning_course wiki!

# Tips

Installing some fancy features to your Jupyter Notebooks through [`nbextensions`](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/install.html).

```
conda activate <your environ>  # ignore this line if you don't use an especific environ
pip install jupyter_contrib_nbextensions
jupyter contrib nbextension install [--user]  # add the user flag if you are not sys.admin.
```

Launch Jupyter under your certain environ and check for the extensions on the `Nbextensions` tab.

Interesting ones:
* Ruler
* Toc2