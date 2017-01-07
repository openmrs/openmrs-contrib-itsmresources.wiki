## License
MPL 2.0

## Server
thika.openmrs.org

# OpenMRS Quiz Grader

Per our [Dev Stages](http://om.rs/devstages), new developers are 
considered `/dev/null` until they successfully complete a quiz on 
basic OpenMRS development to become `/dev/1`.

The Quiz Grader is a small, dockerized node app that scans a 
Google Spreadsheet containing /dev/1 quiz submissions and grades them. 
Respondents are notified via a Talk message. Those who pass are 
automatically granted the Smart Developer badge.

## Technical Details

The /dev/1 quiz is administered using a 
[SurveyMonkey](https://surveymonkey.com/) survey. SurveyMonkey is 
connected to [Zapier](https://zapier.com/) through a plugin. A zap 
in Zapier is configured to copy any new entry into a Google 
Spreadsheet owned by infrastructure@. A Google API service account 
was created for the quiz grader with privilege to access the Google 
Sheets API. The spreadsheet is shared with this service account and 
the quiz grader is configured to use the account to have read/write 
access to the spreadsheet. A row near the top of the spreadsheet is 
used as a key against which to grade responses. The grade for each 
respondent is placed in the last column by the quiz grader.

The quiz grader is a simple node express app with a couple custom 
modules to access the Google Spreadsheet and to access OpenMRS Talk. 
The `openmrsbot` user account is used on Talk for sending messages and 
granting badges. The node app is run within a docker container for 
easier and more reliable deployment.

## Setup

* Initially, a Google Sheet plugin in SurveyMonkey was used to export the SurveyMonkey results into a Google sheet under the infrastructure@ account.
* Then, Zapier was used to create a SurveyMonkey zap to copy any new survey responses to the bottom of the spreadsheet and then a webhook called to perform a GET to /ping on the quiz grader server.
* Using the OpenMRS Google account, a Google API service account was created for the quiz grader to access the Sheets API. The key for this account was downloaded in JSON format and included in the config for the node app.
* The API key for openmrsbot on Talk is used for access to OpenMRS Talk.
* thika.openmrs.org was created in Jetstream TACC cluster as an Ubuntu 16.04 LTS server with Docker.

```bash
$ cd /opt
$ sudo git clone https://github.com/bmamlin/openmrs-contrib-quizgrader
$ cd openmrs-contrib-quizgrader
$ sudo docker-compose run --rm app npm install
$ cd app
$ sudo mkdir logs
$ sudo mkdir config
```

The quiz grader configuration was placed into `/opt/openmrs-contrib-quizgrader/app/config/default.json`.

Here's a sample config. `spreadsheetId`, `googleKey`, `apiUsername`, and `apiKey` were changed to production values.

```json
{
	"grader": {
		"passingGrade": 60,
		"badgeName": "Smart Developer",
		"minIntervalSeconds": 30
	},
	"quizSheet": {
		"spreadsheetId": "234lk234jlwlk3j4lGTfjw2e3kJL334kjfjr3kj334fw",
		"keyRow": 2,
		"nameCol": "K",
		"openmrsIdCol": "L",
		"emailCol": "M",
		"issueCol": "N",
		"pullRequestCol": "O",
		"responseStartRow": 3,
		"responseStartCol": "P",
		"responseEndCol": "AZ",
		"gradeCol": "BA"
	},
	"googleKey": {
		"type": "service_account",
		"project_id": "name-of-project",
		"private_key_id": "cae0016f10535e205f560bf226ad75ab33dcd4dc",
		"private_key_id": "...",
		"private_key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
		"client_email": "username@name-of-project.iam.gserviceaccount.com",
		"client_id": "394984690303484508303",
		"auth_uri": "https://accounts.google.com/o/oauth2/auth",
		"token_uri": "https://accounts.google.com/o/oauth2/token",
		"auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
		"client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/username%name-of-project.iam.gserviceaccount.com"
	},
	"discourse": {
		"host": "talk.openmrs.org",
		"apiUsername": "username",
		"apiKey": "..."
	}
}
```

## Checking logs

Logs are rotated monthly are located in 
`/opt/openmrs-contrib-quizgrader/app/logs/`.

To view the latest logs:

```bash
$ sudo less /opt/openmrs-contrib-quizgrader/app/logs/quizgrader.log
```

## Restarting if stopped

By default, the docker container is designed to always restart itself 
(so should survive a reboot). If it died for some reason, check the 
logs for evidence of bugs and restart the service:

```bash
$ sudo su - root
$ cd /opt/openmrs-contrib-quizgrader
$ docker-compose down
$ docker-compose up -d
```

Verify the service is listening by examining the tail of the log:

```bash
$ tail app/logs/quizgrader.log
```

To restart if it stopped:
```
$ ssh ndu.openmrs.org
$ sudo su root -
# docker start teleirc
```

## Troubleshooting

Burke Mamlin (@burke) created the quiz grader, which will explain 
why it's so lame.

Source is availabe at https://github.com/bmamlin/openmrs-contrib-quizgrader
