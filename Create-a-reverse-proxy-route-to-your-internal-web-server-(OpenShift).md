This short guide will show you how to publish (expose) your web server to the public for demonstration and testing. 

1. Login to the OpenShift cloud console at https://cloud.crl.coloradomesa.edu using your CSMS Server Account.
2. Create a project if you haven't already. Name it something applicable to your current project. 
3. Use the templates below and fill in applicable information
```
kind: Service
apiVersion: v1
metadata:
  name: <your-service-name>
spec:
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 80
---
kind: Endpoints
apiVersion: v1
metadata:
  name: <your-service-name>
  labels:
    app: <your-service-name>
subsets: 
- addresses:
  - ip: "<ip of your server>"
  ports:
  - name: "http"
    port: 80
---
apiVersion: v1
kind: Route
metadata:
  name: <your-service-name>
spec:
  host: <your application>.crl.coloradomesa.edu
  to:
    kind: Service
    name: <your-service-name>
```
- Replace ``<your-service-name>`` with a descriptive name for your web application - All fields with this mark *must* be the same name for these three definitions to connect to each other.
- Replace the ``host:`` field with your desired hostname. We prefer that you use a subdomain of crl.coloradomesa.edu but you can use your own domain as long as you point it's DNS record at our public IP. (get our public ip by running ``ping crl.coloradomesa.edu`` in your terminal)
- Replace the field ``ip:`` with the internal LAN ip of your web server
- Optionally, change the ports pointing to your server. In the service definition, ``port:`` can be anything, but  ``targetPort:`` MUST match the port on the endpoint. 
- P.S - The path of connections follows this: ``Route -> Service -> Endpoint`` 
4. After you have edited this file, click "Add to project" on the cloud console at the top of the page.
5. Go to "Import YAML / JSON" and paste the file contents in this editor. Verify all fields before proceeding.
6. When you are ready, click "create"
- In about 10-30 seconds, your route should be published and available. Go to the overview and it should show you your route and service that you just created. The endpoint will not be visible from the overview, so you may have to use the CLI to verify that the endpoint deployed properly. 