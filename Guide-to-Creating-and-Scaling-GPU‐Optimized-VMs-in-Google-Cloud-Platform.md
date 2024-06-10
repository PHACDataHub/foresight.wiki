### Creating Instance Templates

#### Step 1: Create an Instance Template in Europe West 4
This step involves creating an instance template in the Google Cloud Platform. An instance template is a resource that defines the machine type, image, and other settings used to create virtual machines (VMs).

```bash
gcloud alpha compute instance-templates create llama2-dws-us \
    --region=us-east5 \
    --machine-type=a2-ultragpu-2g \
    --instance-termination-action=delete \
    --on-host-maintenance=terminate \
    --reservation-affinity=none \
    --image=<image-name> \
    --image-project=ubuntu-os-cloud \
    --max-run-duration=6h \
    --scopes=cloud-platform
```

**Explanation of Command Elements:**

- `gcloud alpha compute instance-templates create`: This command creates a new instance template.
- `llama2-dws-us`: The name of the instance template.
- `--region=us-east5`: Specifies the region where the template is located. 
- `--machine-type=a2-ultragpu-2g`: Defines the type of machine to use, which in this case is optimized for GPU applications.
- `--instance-termination-action=delete`: Determines the action on instance termination, which is to delete the instance.
- `--on-host-maintenance=terminate`: Specifies that the instance should be terminated rather than migrated or paused during host maintenance.
- `--reservation-affinity=none`: Sets the instance's affinity to no specific reservation.
- `--image=<image-name>`: The specific OS image to use for instances created from this template.
- `--image-project=ubuntu-os-cloud`: The project that contains the specified image.
- `--max-run-duration=6h`: The maximum duration that an instance can run (optional and can be removed if causing conflicts).
- `--scopes=cloud-platform`: Specifies the access scopes for the instances, allowing full access to all Cloud Platform services.

### Managing Instance Groups

#### Step 2: Create a Managed Instance Group in US East 5
Create a managed instance group using the previously created instance template. The group starts with zero instances.

```bash
gcloud alpha compute instance-groups managed create dws-a3-us \
    --template=llama2-dws-us \
    --size=0 \
    --zone=us-east5-b \
    --default-action-on-vm-failure=DO_NOTHING
```

**Explanation of Command Elements:**

- `gcloud alpha compute instance-groups managed create`: Command to create a new managed instance group.
- `dws-a3-us`: Name of the managed instance group.
- `--template=llama2-dws-us`: Specifies the instance template to use for this group.
- `--size=0`: Initial size of the instance group.
- `--zone=us-east5-b`: Specifies the zone within the region where the instance group is located.
- `--default-action-on-vm-failure=DO_NOTHING`: Action to take if an instance in the group fails; in this case, do nothing.

### Manual Scaling

#### Step 3: Scale Up the Managed Instance Group
Manually adjust the size of the instance group to meet demand.

```bash
gcloud compute instance-groups managed resize dws-a3-us --size=1 --zone=us-east5-b
```

**Explanation of Command Elements:**

- `gcloud compute instance-groups managed resize`: Command to resize an existing managed instance group.
- `dws-a3-us`: Name of the managed instance group to resize.
- `--size=1`: The new size of the instance group.
- `--zone=us-east5-b`: The zone where the instance group is located.

#### Step 5: Scale Down the Managed Instance Group
Reduce the size of the instance group when demand decreases.

```bash
gcloud compute instance-groups managed resize dws-a3-us --size=0 --zone=us-east5-b
```
