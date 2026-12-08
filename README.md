# my-java-app

Simple Java + Gradle app used to practice GitHub Actions and Docker.

## Setup (run once)
```bash
gradle wrapper        # generates gradlew, gradlew.bat and gradle/
./gradlew build       # builds build/libs/my-java-app-1.0.0.jar
docker build -t my-java-app .
docker run my-java-app
```

## Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/my-java-app.git
git push -u origin main
```
