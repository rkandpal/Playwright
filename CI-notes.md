https://www.youtube.com/watch?v=pm1FJq-2bjo
https://github.com/darinpope/jenkins-example-playwright/blob/main/Jenkinsfile

pipeline {
agent {
docker {
image 'mcr.microsoft.com/playwright:v1.17.2-focal'
}
}
stages {
stage('install playwright') {
steps {
sh '''
npm i -D @playwright/test
npx playwright install
'''
}
}
stage('help') {
steps {
sh 'npx playwright test --help'
}
}
stage('test') {
steps {
sh '''
npx playwright test --list
npx playwright test
'''
}
post {
success {
archiveArtifacts(artifacts: 'homepage-_.png', followSymlinks: false)
sh 'rm -rf _.png'
}
}
}
}
}

======================================

https://playwright.dev/docs/ci#jenkins

pipeline {
agent { docker { image 'mcr.microsoft.com/playwright:v1.53.0-noble' } }
stages {
stage('e2e-tests') {
steps {
sh 'npm ci'
sh 'npx playwright test'
}
}
}
}

======================================

npm install
npx playwright install
npx playwright test test/example.spec.js --project=chromium --headed

https://github.com/Mukesh-50/PlaywrightDemo

https://www.youtube.com/watch?v=FZ5NlP1hL9A&t=13s

======================================
