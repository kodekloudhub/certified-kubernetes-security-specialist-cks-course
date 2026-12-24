# CKS Challenge 4

[Take me to the lab!](https://app.kodekloud.com/learn/course/cks-challenges/module/624cd49b-715f-45e8-9959-372425b771a6/lesson/ffb3a135-7fa7-4233-9f00-42618d3f14f9)

Please note that the competition status for CKS Challenges is ended. Please do not submit a solution. It will not be scored.

# Challenge

There are a number of Kubernetes objects created inside the `omega`, `citadel` and `eden-prime` namespaces. However, several suspicious/abnormal operations have been observed in these namespaces!.

For example, in the `citadel` namespace, the application called `webapp-color` is constantly changing! You can see this for yourself by clicking on the `citadel-webapp` link and refreshing the page every 30 seconds. Similarly there are other issues with several other objects in other namespaces.

To understand what's causing these anomalies, you would be required to configure `auditing` in Kubernetes and make use of the Falco tool.

Inspect the issues in detail by clicking on the icons of the interactive architecture diagram in the lab and complete the tasks to secure the cluster. Once done click on the `Check` button to validate your work.

![Diagram](../../images/challenge-4.png)

Do the tasks in this order

1.  <details>
    <summary>Explore the challenge</summary>

    Click on all the icons individually and read the tasks. There is some important information within.

    <details>
    <summary>Reveal</summary>

    The `rb` (RoleBinding) icon in the `citadel` namespace yields the following information. The `role` icon says much the same about the role.

    > Delete the rolebinding causing the constant deletion and creation of the configmaps and pods in this namespace.

    So, this identifies the objects we need to audit in the next task: `pods` and `configmaps`.

    You can also confirm this for yourself. List the objects in `citadel`, wait a minute, and list them again. The pod and the configmap have been re-created (their `AGE` has reset), but the service has not:

    ```bash
    kubectl get pods,configmaps,services -n citadel
    sleep 60
    kubectl get pods,configmaps,services -n citadel
    ```

    </details>
    </details>

1.  <details>
    <summary>Auditing/audit-log</summary>

    * The audit policy file should be stored at `/etc/kubernetes/audit-policy.yaml`
    * Create a single rule in the audit policy that will record events for the two object types that are constantly being deleted and re-created (the abnormal behaviour) in the `citadel` namespace. This rule should however be applied to all three namespaces shown in the diagram at a `metadata` level. Omit the `RequestReceived` stage.
    * Use a volume called `audit` that will mount only the file `/etc/kubernetes/audit-policy.yaml` from the controlplane inside the api server pod in a read only mode.
    * `audit-log-path set` to `/var/log/kubernetes/audit/audit.log`

    <details>
    <summary>Reveal</summary>

    1. Create the audit policy
        1. Open the new policy file in

            ```bash
            vi /etc/kubernetes/audit-policy.yaml
            ```
        1. Create the requested policy

            ```yaml
            apiVersion: audit.k8s.io/v1
            kind: Policy
            omitStages:             # Omit RequestReceived
              - RequestReceived
            rules:
              - level: Metadata     # New rule at Metadata level
                resources:          # for pods and configmaps
                - group: ""
                  resources:
                  - pods
                  - configmaps
                namespaces:         # in all three namespaces
                - omega
                - citadel
                - eden-prime
            ```

        1. Mount the policy in api-server
            1. Create the directory for the audit log first, or api-server will fail to come up
                ```bash
                mkdir -p /var/log/kubernetes/audit
                ```
            1. Edit api-server manifest
                ```bash
                vi /etc/kubernetes/manifests/kube-apiserver.yaml
                ```
            1. Add the required arguments to enable auditing
                ```yaml
                    - --audit-log-path=/var/log/kubernetes/audit/audit.log
                    - --audit-policy-file=/etc/kubernetes/audit-policy.yaml
                ```
            1. Add volumes (to any existing volumes) for the audit policy and log
                ```yaml
                  volumes:
                  - name: audit-log
                    hostPath:
                      path: /var/log/kubernetes/audit/
                      type: DirectoryOrCreate
                  - name: audit
                    hostPath:
                      path: /etc/kubernetes/audit-policy.yaml
                      type: File  # <- satifies requirement "will mount only the file"
                ```
            1. Add volumeMounts (to any existing ones) for these volumes
                ```yaml
                    volumeMounts:
                    - name: audit-log
                      mountPath: /var/log/kubernetes/audit/
                      readOnly: false
                    - name: audit
                      mountPath: /etc/kubernetes/audit-policy.yaml
                      readOnly: true      # <- The file should be immutable
                ```
            1. Save and exit `vi`. Wait for api-server to restart. If it does not, know how to [diagnose crashing API server](https://github.com/kodekloudhub/community-faq/blob/main/docs/diagnose-crashed-apiserver.md).

    </details>
    </details>

1.  <details>
    <summary>Falco</summary>


    * Install the 'falco' utility version 0.33.1 (do not upgrade to a newer release) on the controlplane node and start it as a systemd service

    <details>
    <summary>Reveal</summary>

    In the current version of the lab, falco 0.33.1 is already installed. Check with

    ```bash
    falco --version
    systemctl status falco
    ```

    If it is not installed, install it like this:

    ```bash
    # Update apt indexes
    apt-get update -y

    # Install prerequiste and falco
    apt-get -y install linux-headers-$(uname -r) falco=0.33.1
    ```

    `apt` will start it as a service for you.

    </details>
    </details>

1.  <details>
    <summary>file-output</summary>

    * Configure falco to save the event output to the file `/opt/falco.log`

    <details>
    <summary>Reveal</summary>

    1. Open `/etc/falco/falco.yaml` in `vi`,  find the file output section and make it like this
        ```yaml
        file_output:
          enabled: true
          keep_alive: false
          filename: /opt/falco.log
        ```
    1. Reload falco
        ```bash
        systemctl restart falco
        ```

    </details>
    </details>

1.  <details>
    <summary>security report</summary>

    * Inspect the API server audit logs and identify the user responsible for the abnormal behaviour seen in the `citadel` namespace. Save the name of the `user`, `role` and `rolebinding` responsible for the event to the file `/opt/blacklist_users` file (comma separated and in this specific order).
    * Inspect the falco logs and identify the pod that has events generated because of packages being updated on it. Save the namespace and the pod name in the file `/opt/compromised_pods` (comma separated - namespace followed by the pod name)

    <details>
    <summary>Reveal</summary>

    1.  Inspect audit logs.

        Audit logs are JSON, one JSON record per line of the log file, and we know we are looking for `citadel`. Do a cursory scan of a few log lines to understand the structure. Use `jq` tool for format the log lines in a legible manner.

        ```bash
        cat /var/log/kubernetes/audit/audit.log | grep citadel | head -4 | jq .
        ```

        All the required information is likely there in the JSON you can see now, however let's improve the search with a `jq` filter to select delete events, since that is what we are looking for

        ```bash
        cat /var/log/kubernetes/audit/audit.log | grep citadel | jq 'select (.verb == "delete")'
        ```

        And there we have it. Pretty much all the records identify the perpetrator and the role/rolebinding being used.

        Save results

        ```bash
        echo 'agent-smith,important_role_do_not_delete,important_binding_do_not_delete' > /opt/blacklist_users
        ```

    1.  Inspect falco logs

        1.  Inspect logs

            We've been told to look for something to do with packages:

            ```bash
            grep -i package /opt/falco.log
            ```

            Output (the timestamp, pid and container ID will be different for you):

            ```
            15:27:26.339623080: Error Package management process launched in container (user=<NA> user_loginuid=-1 command=apt install nginx pid=12317 container_id=6f8732312c05 container_name=<NA> image=<NA>:<NA>)
            ```

        1. Identify pod

            In the current version of the lab, falco does not show the container name (`container_name=<NA>`), so we can't read the pod from the log line. We do have the container ID, so we can ask the container runtime which pod that container belongs to. Use the `container_id` from your own output:

            ```bash
            crictl inspect 6f8732312c05 | jq -r '.status.labels | ."io.kubernetes.pod.namespace" + "," + ."io.kubernetes.pod.name"'
            ```

            Output:

            ```
            eden-prime,eden-software2
            ```

            So we can determine

            * Namespace is `eden-prime`
            * Pod name is `eden-software2`

        1. Save results

            ```bash
            echo 'eden-prime,eden-software2' > /opt/compromised_pods
            ```


    </details>
    </details>

1.  <details>
    <summary>eden-prime/pod</summary>


    * Delete pods belonging to the `eden-prime` namespace that were flagged in the 'Security Report' file `/opt/compromised_pods`. Do not delete the non-compromised pods!

    <details>
    <summary>Reveal</summary>


    Using the pod discovered in the previous task with falco log:

    ```bash
    kubectl delete pod -n eden-prime eden-software2
    ```

    </details>
    </details>

1.  <details>
    <summary>citadel/deploy</summary>

    * Delete the rolebinding causing the constant deletion and creation of the configmaps and pods in this namespace. Do not delete any other rolebinding!

    <details>
    <summary>Reveal</summary>

    Refer to what was found in the audit log

    ```
    kubectl delete rolebinding -n citadel important_binding_do_not_delete
    ```

    </details>
    </details>

1.  <details>
    <summary>citadel/secret</summary>

    * Delete the role causing the constant deletion and creation of the configmaps and pods in this namespace. Do not delete any other role!

    <details>
    <summary>Reveal</summary>


    Refer to what was found in the audit log

    ```
    kubectl delete role -n citadel important_role_do_not_delete
    ```
    </details>
    </details>

# Automate the lab in a single script!

As DevOps engineers, we love everything to be automated!

<details>
<summary>Automation Script</summary>

Paste this entire script to the lab terminal, sit back and enjoy!<br/>
When the script completes, you can press the `Check` button and the lab will be complete!

```bash
{
start_time=$(date '+%s')

##
## Auditing
##


# Policy
echo "Create audit policy"
cat <<EOF > /etc/kubernetes/audit-policy.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages:
  - RequestReceived
rules:
  - level: Metadata
    resources:
    - group: ""
      resources:
      - pods
      - configmaps
    namespaces:
    - omega
    - citadel
    - eden-prime
EOF


# Patch api-server
echo "Patch api server"
cp /etc/kubernetes/manifests/kube-apiserver.yaml /etc/kubernetes/kube-apiserver.yaml
mkdir -p /var/log/kubernetes/audit/

api_container_id=$(crictl ps | grep apiserver | cut -f 1 -d ' ')

yq -i e '.spec.containers[0].command += [
    "--audit-policy-file=/etc/kubernetes/audit-policy.yaml",
    "--audit-log-path=/var/log/kubernetes/audit/audit.log"
    ] |
    .spec.volumes += [
        {"name": "audit-log", "hostPath":{"path":"/var/log/kubernetes/audit/", "type": "DirectoryOrCreate"}},
        {"name": "audit", "hostPath":{"path":"/etc/kubernetes/audit-policy.yaml", "type": "File"}}
     ]   |
    .spec.containers[0].volumeMounts += [
        {"mountPath": "/var/log/kubernetes/audit/", "name": "audit-log", "readOnly": false},
        {"mountPath": "/etc/kubernetes/audit-policy.yaml", "name": "audit", "readOnly": true}
     ]' \
    /etc/kubernetes/manifests/kube-apiserver.yaml

systemctl restart kubelet

echo "Waiting for API server to restart..."

# Wait for API server restart (gets a new container ID)
new_id=''

while [ -z "$new_id" -o "$api_container_id" = "$new_id" ]
do
    sleep 2
    new_id=$(crictl ps | grep apiserver | cut -f 1 -d ' ')
    echo "API server container id is $new_id"
done

##
## Falco
##
echo "Install/configure falco"

apt-get update -y
apt-get -y install linux-headers-$(uname -r) falco=0.33.1

# Set file output
yq -i e '.file_output.filename = "/opt/falco.log" | .file_output.enabled = true' /etc/falco/falco.yaml

systemctl restart falco


##
## Security report
##

# Falco alert
# Get container id of pod causing falco alerts
echo "Waiting for falco to log the issue"
container_id=''

while [ -z "$container_id" ]
do
    sleep 1
    [ -f /opt/falco.log ] && container_id=$(cat /opt/falco.log | grep 'Package management process' | head -1 | grep -Eo 'container_id=[0-9a-f]+' | cut -d '=' -f 2)
done

# Get pod ID from crictl
pod_id=$(crictl ps -o json -id $container_id | jq -r '.containers[0].podSandboxId')

# Get pod/ns from crictl
json=$(crictl pods -o json -id $pod_id)
pod_name=$(echo $json | jq -r '.items[0].metadata.name')
pod_namespace=$(echo $json | jq -r '.items[0].metadata.namespace')

# Save to file
echo "${pod_namespace},${pod_name}" > /opt/compromised_pods

# delete pod
kubectl delete pod -n $pod_namespace $pod_name --force

# Audit alert - we are looking for configmap and pod being created
# We can take either since its the same role
echo "Wating for API server to log event"
log_event=''

while [ -z "$log_event" ]
do
    sleep 1
    [ -f /var/log/kubernetes/audit/audit.log ] && log_event=$(cat /var/log/kubernetes/audit/audit.log 2>/dev/null | grep -i citadel | egrep -v '"get|"watch|"list' 2>/dev/null | head -1 -)
done

user=$(echo $log_event | jq -r '.impersonatedUser.username')
reason=$(echo $log_event | jq -r '.annotations."authorization.k8s.io/reason"')

# Extract role and binding from reason
binding=$(echo $reason | grep -Eo 'RoleBinding "[^"]+' | cut -d '"' -f 2)
role=$(echo $reason | grep -Eo 'Role "[^"]+' | cut -d '"' -f 2)

# The binding is reported as name/namespace - keep only the name
binding=$(echo $binding | cut -d '/' -f 1)

echo "${user},${role},${binding}" > /opt/blacklist_users

# delete role and binding
kubectl delete role -n citadel $role
kubectl delete rolebinding -n citadel $binding

end_time=$(date '+%s')
duration=$(( end_time - start_time ))
echo "Complete in ${duration}s"
}
```

</details>