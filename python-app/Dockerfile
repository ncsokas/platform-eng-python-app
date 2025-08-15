FROM python:3.13-alpine

# copy to current dir
COPY ./requirements.txt .

RUN pip3 install -r ./requirements.txt

COPY ./src /src

CMD ["python3", "/src/app.py"]