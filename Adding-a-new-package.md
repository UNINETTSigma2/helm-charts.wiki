### Before reading this, you should know ...
- ... what [Docker](https://docs.docker.com/get-started/) is
- ... what [Kubernetes objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/kubernetes-objects/) (such as Deployments and Ingresses) are
- ... the basic structure of [Kubernetes YAML](https://www.mirantis.com/blog/introduction-to-yaml-creating-a-kubernetes-deployment/) files


## What is a package?
A package is a collection of files describing how to construct an
application. These files describe how the different parts of the application
should be created (for instance which webserver to use) and how it is allowed to
interact with other applications (ex. if the application should be available
to the outside world, which ports it should use etc.).

Technically packages uses an extension of the Helm /chart/ (link) packaging format,
which provides a generic way of describing Kubernetes objects.

### Creating a new package
The different elements of a package is best shown through an example. The
following section will describe how to create a package capable of creating a
Jupyter notebook.

Usually packages have the structure seen below
#### File structure
```
jupyter/
    Chart.yaml              # metadata describing the package/chart
    README.md               # (Optional) providees general information about the chart
    resources.yaml          # (Optional) describes which third-party resources this package supports
    values.yaml             # default configuration values
    templates/              # (will be described below)
    templates/_helpers.tpl
```
If you are following this example from home, you are should create a similar file tree now.

##### Defining package metadata (`Chart.yaml`)
Some metadata is required for a package to function correctly.
A file called `Chart.yaml` is used to store this metadata. The`Chart.yaml`
that will be used in the Jupyter package is shown below.

```yaml
apiVersion: v1                     # chart API version, always "v1"
name: jupyter                      # package name
description: Jupyter               # a short sentence describing the package.
version: 1.0.0                     # package version (in SemVer 2 format)
maintainers:
  - name: My Name
    email: me@domain.mail
home: https://package.com          # package homepage
icon: https://package.com/pic.png  # package icon
```

##### User-friendly package information (`README.md`)
In order to make the package more user-friendly, a `README.md` is
recommended. This file provides general information about the package, such
as what application the package creates and how to use it.

The `README.md` for our Jupyter notebook may look like the following file:
```
# Jupyter notebook

[Jupyter Notebook](http://jupyter.org/) is an open-source web application that
allows you to create and share documents that contain live code, equations,
visualizations and narrative text. Uses include: data cleaning and transformation,
numerical simulation, statistical modeling, data visualization, machine learning, and much more.
```

##### Handling user input
We want the user to be able to specify certain parts of the application
configuration. A package contains a `values.yaml` file that contains default
values that can be overridden by the user.

When creating the Jupyter notebook, we want the user to be able to allocate a
custom amount of resources, as well as specifiying which host the
application will be using.

The following `values.yaml` file contains values that does this
```yaml
ingress:
  host: "local-chart.example.com"
resources:
  requests:
    cpu: 100m
    memory: 512Mi
  limits:
    cpu: 300m
    memory: 1Gi
```
So, if specifies that the host should be `foo.bar.interwebz.cat` when installing the application,
the value of `ingress.host: "local-chart.example.com"` will be replaced with the user input.

when later creating the Kubernetes object templates,
these values can be referenced like this `{{ .Values.ingress.host }}`.

##### Creating Kubernetes objects (`templates/`)
As we want make it possible for the user to specify how certain aspects of a
application should be created, we need generic /templates/ that can be used to
create Kubernetes objects. These templates are stored in the `templates/` directory.

Templates are written in [Go template syntax](https://golang.org/pkg/text/template/) with some additional functions added by Helm. See [the Helm template guide](https://github.com/kubernetes/helm/blob/master/docs/chart_template_guide/functions_and_pipelines.md) for more information.

A template is mostly just a definition of a Kubernetes object, but with the ability to insert variables into parts of the template. Below an example of a template is shown
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: secret
type: Opaque
data:
  psst: {{ .Values.very_secret | b64enc }} # <-- this uses the Go templating engine to insert some secret data
```

##### A quick detour to user defined functions (`templates/_helpers.tpl`)
In order to make the package easier to maintain, it is useful to define functions or commonly used variables.

Below the `_helpers.tpl` file we will use for the Jupyter notebook is shown.
```
{{/*
Create a default fully qualified app name.
We truncate at 63 chars because some Kubernetes name fields are limited to this (by the DNS naming spec).
*/}}
{{/* vim: set filetype=mustache: */}}

{{/*
Create a default fully qualified app name.
We truncate at 63 chars because some Kubernetes name fields are limited to this (by the DNS naming spec).
*/}}
{{- define "fullname" -}}
{{- $name := default .Chart.Name -}}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" -}}
{{- end -}}

{{- define "oidcconfig" -}}
{
  "proxy": {
    "target": "http://localhost:8888"
  },
  "engine": {
    "client_id": "{{ .Values.appstore_generated_data.dataporten.id }}",
    "client_secret": "{{ .Values.appstore_generated_data.dataporten.client_secret }}",
    "issuer_url": "https://auth.dataporten.no",
    "redirect_url": "https://{{ .Values.ingress.host }}/oauth2/callback",
    "scopes": "{{- join "," .Values.appstore_generated_data.dataporten.scopes -}}",
    "signkey": "{{ randAlphaNum 60 }}",
    "token_type": "",
    "jwt_token_issuer": "",
    "groups_endpoint": "https://groups-api.dataporten.no/groups/me/groups",
    "xhr_endpoints": "",
    "authorized_principals": "{{- join "," .Values.appstore_generated_data.dataporten.authorized_groups -}}",
    "twofactor": {
      "all": false,
      "principals": "",
      "acr_values": "",
      "backend": ""
    },
    "logging": {
      "level": "info"
    }
  },
  "server": {
    "port": 8080,
    "health_port": 1337,
    "cert": "cert.pem",
    "key": "key.pem",
    "readtimeout": 10,
    "writetimeout": 20,
    "idletimeout": 120,
    "ssl": false,
    "secure_cookie": false
  }
}
{{- end -}}
```
The template above defines a variable called `fullname` which ensures that the application name is valid in Kubernetes. Another variable called "oidcconfig" is also defined, which contains the JSON config required to use a component we will create soon.
To use this variable, the following syntax is used `{{ template "fullname" . }}`.

Knowing that we can use functions and variables from `templates/_helpers.tpl`, we can continue creating our regular templates.
Our Jupyter notebook will consist of the following components:
1. A proxy which provides Dataporten authentication
2. The Jupyter notebook
3. A webserver which exposes the application to the outside world

We will begin by creating a Dataporten proxy. In order to make the application easy
to manage and scale, we will use a Kubernetes Deployment object as shown below.

```yaml
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: {{ template "fullname" . }} # This is replaced with the uniquely generated application name
spec:
  replicas: 1
  template:
    metadata:
      annotations:
        checksum/config: {{ include "oidcconfig" . | sha256sum }} # To ensure that the deployment is restarted if the oidcconfig changes
      labels:
        app: {{ template "fullname" . }} # This is to make the application easier to select later
    spec:
      volumes:
        - name: oidcconfig
          secret:
            secretName: {{ template "fullname" . }}
      containers:
      - name: auth-proxy
        image: quay.io/uninett/goidc-proxy:v1.1.2
        imagePullPolicy: Always
        env:
          - name: DATAPORTEN_CLIENTID
            valueFrom:
              secretKeyRef:
                name: {{ template "fullname" . }}
                key: dataporten_client_id
          - name: DATAPORTEN_CLIENTSECRET
            valueFrom:
              secretKeyRef:
                name: {{ template "fullname" . }}
                key: dataporten_client_secret
        ports:
          - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
          initialDelaySeconds: 30
          timeoutSeconds: 30
        volumeMounts:
          - name: oidcconfig
            mountPath: /conf
        workingDir: /conf
```


##### Specifying supported third-party resources (`resources.yaml`)
To make it easier for third-parties to provide custom resources, it is possible
to specify which third-party resources a package supports. A third-party
plugin can for instance be used to get information from a API and then insert
the value into the templates.

#### Testing
#### Debugging
### Example

#### Submitting a package
