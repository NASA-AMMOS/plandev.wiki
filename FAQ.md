This page contains frequently asked questions and answers for Aerie.

### Questions

1. [I am developing a mission model. When I build the adaptation, how do I get it to automatically update in the UI without having to re-upload it every time?](#i-am-developing-a-mission-model-when-i-build-the-mission-model-how-do-i-get-it-to-automatically-update-in-the-ui-without-having-to-re-upload-it-every-time)
1. [How do I upload an adaptation to Aerie using the Python requests library?](#how-do-i-upload-a-mission-model-to-aerie-using-the-python-requests-library)

### I am developing an adaptation. When I build the mission model, how do I get it to automatically update in the UI without having to re-upload it every time?

You will need to run Aerie locally to do this. See the [deployment documentation](https://github.com/NASA-AMMOS/aerie/blob/develop/docs/deployment.md#deployment) for specifics. On your local host machine, create a directory to store mission model files. Here is where I did it on my machine:

```sh
mkdir /Users/ccamargo/Projects/mission_model_files
```

Edit the [docker-compose.yml](https://github.com/NASA-AMMOS/aerie/blob/develop/scripts/docker-compose-aerie/docker-compose.yml) file to mount your mission model files in your newly created directory instead of inside a docker volume. See the `volumes` section:

```yml
merlin:
  ...
  volumes:
    - /Users/ccamargo/Projects/adaptation_files:/usr/src/app/mission_model_files
```

Start the system with docker-compose:

```sh
docker-compose up --build --detach
```

Build your mission model and note the name of the output `.jar`. In this example we will use `mission-model.jar`:

```sh
cd mission-model # Change to your mission model directory
./gradlew build # Outputs 'build/libs/mission-model.jar'
```

Next upload your mission model to Aerie. Make sure the `name` field of the mission model matches the name of the `.jar`. In this example `name == 'mission model'`. You can do this in the UI (recommended), or with a GQL query (you will need to use a GQL client that supports file upload):

```gql
mutation CreateAdaptation($file: Upload!) {
  createAdaptation(
    file: $file
    mission: "test"
    name: "adaptation"
    owner: "test"
    version: "1.0.0"
  ) {
    message
    success
  }
}
```

After the upload succeeds, you should see your mission model `.jar` in your mounted directory. In this example:

```
/Users/ccamargo/Projects/adaptation_files/mission-model.jar
```

Create and open a plan in the UI using this mission model and make sure the activity dictionary loads correctly.

Finally, make edits, rebuild your mission model, overwrite the `mission-model.jar` file in your mounted `mission_model_files` directory, and restart the Merlin service. You can follow these commands (or add them to a local build script for quick iteration):

```sh
cd adaptation
./gradlew build
rm /Users/ccamargo/Projects/mission_model_files/mission-model.jar
cp ./build/libs/mission-model.jar /Users/ccamargo/Projects/mission_model_files
docker restart docker-compose-aerie_merlin_1
```

This will automatically update the mission model `.jar`, and thus all associated plans with that mission model. Refresh the plan in the UI to see the mission model changes.

### How do I upload an mission model to Aerie using the Python [requests](https://docs.python-requests.org/en/master/) library?

You need to build a request using the [GraphQL multipart request specification](https://github.com/jaydenseric/graphql-multipart-request-spec). Here is an example:

```python
import json
import requests

url = 'http://localhost:27184' # URL of GraphQL Apollo server.
fileName = 'adaptation.jar'
fileJar = open(fileName, 'rb')
fileType = 'application/java-archive'
headers = { 'authorization': '' } # Add your auth token here.
query = """
  mutation CreateAdaptation(
    $file: Upload!
    $mission: String!
    $name: String!
    $owner: String!
    $version: String!
  ) {
    createAdaptation(
      file: $file
      mission: $mission
      name: $name
      owner: $owner
      version: $version
    ) {
      id
      message
      success
    }
  }
"""
operations = json.dumps({
  'query': query,
  'variables': {
    'file': None,
    'mission': 'test',
    'name': 'adaptation',
    'owner': 'test',
    'version': '1.0.0'
  }
})
map = json.dumps({
  'file': ['variables.file']
})
data = {
  'operations': operations,
  'map': map
}
files = {
  'file': (fileName, fileJar, fileType)
}

response = requests.post(url, files=files, data=data, headers=headers)
result = response.json()
print(result)
```