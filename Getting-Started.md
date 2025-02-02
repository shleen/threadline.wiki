# How to build and run threadline
threadline is an iOS app, with a Django backend. So, we do all of our development on a Macbook and assume the same of you, dear reader.

## Frontend
1. If you do not have Xcode installed yet, [install it](https://developer.apple.com/xcode/).
2. Clone the repo `git clone git@github.com:shleen/threadline.git`
3. Open the folder `threadline/app` in Xcode
4. Run in your chosen simulator or device by clicking the play button or using `Cmd + R`

## Backend
1. Clone the repo `git clone git@github.com:shleen/threadline.git`
2. `cd` into the backend directory `cd threadline/backend`
3. Create a virtual environment, ensure the virtual environment activation file is executable, and activate the virtual environment.
   ```sh
   python -m venv venv
   chmod +x ./venv/bin/activate

   # for bash and zsh, see https://docs.python.org/3/library/venv.html#how-venvs-work for other shells
   source venv/bin/activate
   ``` 
4. Install Django if you do not have it installed `python -m pip install Django`
5. Run the server `python manage.py runserver`


# 3rd-party tools, libraries, SDKs, and APIs used
- [Apple Vision Framework](https://developer.apple.com/documentation/vision/)
- [Weather API](https://www.weather.gov/documentation/services-web-api)