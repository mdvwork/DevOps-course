FROM python:3.12-slim

WORKDIR /app
ENV PYTHONUNBUFFERED=1

COPY app.py .
COPY index.html .

RUN mkdir -p /data && chown -R 10001:10001 /data

USER 10001
EXPOSE 8000
CMD ["python", "app.py"]

LABEL course.student="19022008"