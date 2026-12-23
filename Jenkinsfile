node {
    def appDir = '/var/www/nextjs-app'

    stage('Clean Workspace'){
        echo 'Cleaning Jenkins Workspace'
        deleteDir()
    }

    stage('Clone Repo'){
        echo 'Cloning the repo'
        git(
            branch: 'main',
            url: 'https://github.com/farzeen-ali/CICD-Jenkins-AWS'
        )
    }

    stage('Deploy to EC2'){
        echo 'Deploying to EC2'
        sh '''
    sudo mkdir -p /var/www/nextjs-app
    sudo chown -R jenkins:jenkins /var/www/nextjs-app

    rsync -av --delete \
    --exclude='.git' \
    --exclude='node_modules' \
    ./ /var/www/nextjs-app

    cd /var/www/nextjs-app

    npm install
    npm run build
'''
    }
}