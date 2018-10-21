# Jupyter Notebook

### 1. Anaconda Install
https://www.anaconda.com/download/

### 2. Jupyter Notebook Setting
` $ jupiter notebook --generate-config`<BR>
` $ python -c "import IPython; print(IPython.lib.passwd())"`<BR>
`Enter password:` ← Input Password<BR>
`Verify password:` ← Input Password<BR>
`sha1:*******************************` ← Copy <BR>

### 3. Edit Config
`vim ~/.jupyter/jupyter_notebook_config.py`<BR>
> c = get_config()<BR>
c.NotebookApp.ip = '*'<BR>
c.NotebookApp.open_browser = False<BR>
c.NotebookApp.port = 8080<BR>
c.NotebookApp.password = 'sha1:*******************************' ← Past<BR>

### 4. Jupyter Start
`$ jupyter notebook`

### 5. Access Browser
http://localhost:8080