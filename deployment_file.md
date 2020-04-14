Example of deployment file to be used to deploy a Simulation Manager, through the SOO

```json
{
  "deployments": [ #list of images to be deployed
    {
      "metadata": {
        "name": "storage-manager",  # name of the deployment
        "namespace": "default",
        "generation": 1,
        "labels": { # list of labels to be used
          "k8s-app": "storage-manager"
        }
      },
      "spec": {
        "replicas": 1,  # number of machines on which this deploymeent has to be done
        "selector": {
          "matchLabels": {
            "k8s-app": "storage-manager"
          }
        }
      },
      "template": {
        "metadata": {
          "name": "storage-manager",
          "labels": {
            "k8s-app": "storage-manager"
          }
        },
        "spec": {
          "containers": [ # list of containers to be deployed
            {
              "name": "storage-manager",
              "image": "cpswarm/storage-simulation:latest",   # image to be deployed
              "stdin": "true", # indicate if the standard input has to be used
   	      "env": [ # environment variables to be used
                {
                  "name": "DISPLAY",
                  "value": "localhost:99"
                }
              ],
              "resources": {
                "limits": {
                   "cpu": 7,
                   "memory": "14Gi"
                },
                "requests": {
                    "cpu": 6,
                    "memory": "12Gi"
                }
              },
              "imagePullPolicy": "IfNotPresent"
            },
            {
              "name": "xvfb",
              "image": "metal3d/xvfb",
              "resources": {
                "limits": {
                   "memory": "0.8Gi"
                },
                "requests": {
                   "memory": "600Mi"
                }
              },
              "imagePullPolicy": "IfNotPresent"
            }
          ],
          "nodeSelector": {
            "component": "pert"
          }
        }
      }
    }
  ]
}
```