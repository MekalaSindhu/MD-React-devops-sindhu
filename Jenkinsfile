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
                    	sh 'docker build -t mekala-image .'
                    	sh 'docker rm -f mekalasai-container || true'
                        sh 'docker run -d --name mekalasai-container -p 4000:5000 mekala-image'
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
