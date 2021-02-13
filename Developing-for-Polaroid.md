# Introduction
**Polaroid** utilizes the [Django](https://docs.djangoproject.com/en/3.1/) and [Vue.js](https://vuejs.org/) frameworks for the back-end and front-end respectively, thus, the minimum requirements needed to run and develop for it are:
- Python (>=3.6)
- Pip (>=20)
- Django
- Git

These requirements can be installed in both Windows or Linux (and Mac OS too). This guide will cover the development environment setup in those systems, as well as generic steps that all three would have to follow.

# Environment Setup
## Downloading Python and Git
Before downloading any of the frameworks listed above, you'll need to install Python, Pip and Git into your system.

### Windows
- Download and install the latest version of Python from the [official website](https://www.python.org/downloads/). *(Note: Make sure you select the "Add Python 3.x to PATH" option, otherwise the following steps might not work)*
- Download and install Git from the [official website](https://git-scm.com/downloads).

### Linux (Ubuntu/Debian/Pop-OS)
Run the following command in your terminal (you'll need sudo).
```bash
sudo apt install python3 git
```

## Clonning and setting up **polaroid**
- Open a terminal window and use the following command to pull the repository into your local computer
```bash
git clone https://github.com/TheLastBilly/SOEN341
cd SOEN341
```
- Use the **requirements.txt** file to install the python requirements for the project
```bash
python -m pip install -r requirements.txt
```
- Test your setup by launching **polaroid** from the **polaroid/** folder
```bash
cd polaroid/
python manage.py migrate
python manage.py runserver
```
