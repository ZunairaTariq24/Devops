FROM ubuntu

LABEL maintainer="zunairatariq985@gmail.com"

COPY myfile /app/

RUN echo "my text" >> /app/myfile

ADD https://www.python.org/static/community_logos/python-logo.png /app/

WORKDIR /app

CMD ["cat", "myfile"]
