This page contains frequently asked questions and answers for Aerie.

### Questions

1. [I am developing an adaptation. When I build the adaptation, how do I get it to automatically update in the UI without having to re-upload it every time?](#i-am-developing-an-adaptation-when-i-build-the-adaptation-how-do-i-get-it-to-automatically-update-in-the-ui-without-having-to-re-upload-it-every-time)
1. [How do I upload an adaptation to Aerie using the Python requests library?](#how-do-i-upload-an-adaptation-to-aerie-using-the-python-requests-library)

### I am developing an adaptation. When I build the adaptation, how do I get it to automatically update in the UI without having to re-upload it every time?

You will need to run Aerie locally to do this. See the [deployment documentation](https://github.jpl.nasa.gov/Aerie/aerie/blob/develop/docs/deployment.md#deployment) for specifics. On your local host machine, create a directory to store adaptation files. Here is where I did it on my machine:

```sh
mkdir /Users/ccamargo/Projects/adaptation_files
```

Edit the [docker-compose.yml](https://github.jpl.nasa.gov/Aerie/aerie/blob/develop/scripts/docker-compose-aerie/docker-compose.yml) file to mount your adaptation files in your newly created directory instead of inside a docker volume. See the `volumes` section:

```yml
merlin:
  ...
  volumes:
    - /Users/ccamargo/Projects/adaptation_files:/usr/src/app/adaptation_files
```

Start the system with docker-compose:

```sh
docker-compose up --build --detach
```

Build your adaptation and note the name of the output `.jar`. In this example we will use `adaptation.jar`:

```sh
cd adaptation # Change to your adaptation directory
./gradlew build # Outputs 'build/libs/adaptation.jar'
```

Next upload your adaptation to Aerie. Make sure the `name` field of the adaptation matches the name of the `.jar`. In this example `name == 'adaptation'`. You can do this in the UI (recommended), or with a GQL query (you will need to use a GQL client that supports file upload):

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

After the upload succeeds, you should see your adaptation `.jar` in your mounted directory. In this example:

```
/Users/ccamargo/Projects/adaptation_files/adaptation.jar
```

Create and open a plan in the UI using this adaptation and make sure the activity dictionary loads correctly.

Finally, make edits, rebuild your adaptation, overwrite the `adaptation.jar` file in your mounted `adaptation_files` directory, and restart the Merlin service. You can follow these commands (or add them to a local build script for quick iteration):

```sh
cd adaptation
./gradlew build
rm /Users/ccamargo/Projects/adaptation_files/adaptation.jar
cp ./build/libs/adaptation.jar /Users/ccamargo/Projects/adaptation_files
docker restart docker-compose-aerie_merlin_1
```

This will automatically update the adaptation `.jar`, and thus all associated plans with that adaptation. Refresh the plan in the UI to see the adaptation changes.

### How do I upload an adaptation to Aerie using the Python [requests](https://docs.python-requests.org/en/master/) library?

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
    'name': 'Banananation',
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