pipeline {
  agent any
  tools {nodejs "NodeJS"}
  stages {

    stage('Install Dependencies') {
      steps {
        sh 'npm install'
      }
    }
    stage('Production Build') {
      steps {
		    sh 'npm run build'
      }
    }
    stage('Copy Build files to Web Server Location') {
      steps {
		    sh 'cp -r ./build/* /var/www/html/site3'
      }
    }
    stage('Dockerize & Run') {
        steps {
        	script {
                    	sh 'docker build -t mekalasai .'
                    	sh 'docker rm -f mekalasai || true'
                        sh 'docker run -d --name mekalasai-container -p 8080:5000 mekalasai'
   			 }
		}
    	}
  }
  post { 
        always { 
            cleanWs()
        } 
  }
}
