
Guidelines for upgrading a production self-driving lab in order to minimize downtime, and mitigate risks like data-loss.

# I. Preparing for an Upgrade

## Schedule Downtime

Before anything else, you should schedule downtime for the lab.

1. Notifying lab users and stakeholders about the upgrade in advance
2. Include details about expected timelines, but be clear that these are estimates and that the actual upgrade may take more or less time.
3. We recommend that upgrade downtime is scheduled for the beginning of a work week, when at least 2 staff are available and plan to dedicate their effort to working on the upgrade.

## Backups

Before anything else, you'll want to ensure you have a backup of your lab data, including both files and databases. Even if you have regular/scheduled backups, it's still a good idea to capture a pre-upgrade backup. We highly recommend a 3-2-1 strategy for backups: have at least 3 different copies, on at least 2 different machines, with 1 copy kept offsite

To backup your data:

### Copy-based Backups

1. Stop all running containers, servers, databases etc.
    1. ⚠️ Copying files/directories that are being used by running services can lead to corruption and make your backups unusable! If using this method, you MUST stop all running services/databases first ⚠️
1. Copy the directory/directories containing the volume mounts/data folders, especially
    1. `.madsci` directories used by your managers, nodes, and clients
    1. Data directories for any databases used by your system (postgres, mongodb, redis, minio)13. Copy/version control any definition files (managers, nodes, etc).

### Database Backup Tooling

You can also make use of MADSci's database backup tools to backup running mongodb and postgres databases used by MADSci systems, validate those backups, and restore them as needed. This is especially useful for backing up non-dockerized mongo/postgres databases. TODO: add link to backup tool documentation

## Rollback Plan

Before you begin a migration, it's important to have a checkpoint that you can rollback to if you run into problems or need to cancel the upgrade for any reason.

Use the following checklist as a guide

- [ ] If you have local code, such as local versions of MADSci Node Modules, Experiment Applications and Workflows, or a local copy of MADSci itself, you should ensure that you have copies/backups of these.
- [ ] If using version control software like Git, ensure that all local changes are committed AND PUSHED to a remote branch, and that you have a list of the current branches/commit hashes
- [ ] If you are using python's `venv` or another environment management tool, ensure you have backups/exports of these environments.
- [ ] If using docker, take a backup of all local images (see below)

### Docker Image Backup

Use the below commands to save all current images as tar archives, to capture the complete current state of docker images, allowing for rollback if needed:

This backs up the actual image layers, including ones not on any registry.


```bash
docker images --format '{{.Repository}}:{{.Tag}} {{.ID}}' |
while read repo_tag img_id; do
    if [[ "$repo_tag" == ":" ]]; then
        repo_tag=$img_id
    fi
    docker save "$repo_tag" -o "$repo_tag.tar"
done
```

To restore images later:

```bash
docker load -i <tag>.tar
```

## Validation Experiments

Before beginning the upgrade, you should have one or more validation experiments prepared.

Ideally, these validation experiments should:

1. Include a workflow or workflows that test all nodes integrated into the system
2. Make use of any MADSci manager functionality required by the system: data, resources, locations, experiments, etc.
3. Closely mirror one or more experiments actually run on the system (a dry run version of a production experiment can be a very useful validation experiment)

It is highly recommended that this validation experiment is run on the system _before_ the upgrade, to ensure it works on the current version. This will make debugging issues in `II. Performing the Upgrade` much easier.

## Pre-write Upgrades

- Often times, you can have much of an upgrade pre-implemented prior to beginning the upgrade in earnest.
- For nodes, this is easiest if you have instances of instruments/robots not actively being used in the production lab that you can test an upgraded version on prior to the main system upgrade.
- For managers, you can often have definitions updated in advance, and can sometimes test them with, for instance, simulated nodes
- Applications/Experiments are often the hardest to update in advance, unless you have a simulated/digital twin SDL to test against, but at the very least a first draft of the upgrade can often be written in advance.

# II. Performing the Upgrade

After completing as many of the steps in `I. Preparing for an Upgrade` as possible, and when the scheduled downtime arrives, it's time to perform the upgrade. We recommend a phased approach:

## Managers

First, we should upgrade the managers, as that will make it easier to debug and test other parts of the system. For the time being, you should disable/remove nodes from the workcell manager.

- We recommend upgrading managers one at a time, only starting each manager when we're planning to upgrade it.
- We recommend the following order, skipping any not used in your lab:
    1. Event
    1. Resource
    1. Location
    1. Data
    1. Experiment
    1. Workcell
    1. Lab
- Before starting each manager, check the configuration and definition examples for that manager in MADSci's documentation (TODO: Link) and example lab (TODO: Link) for the target version, and update your configuration as needed.
- When starting each manager, watch the logs during startup. If you see any warnings or errors, address them one by one.
- You may see database schema migration warnings. To address these, please use MADSci's migration tools TODO: add migration tool documentation here

## Nodes

After you've updated all the managers, we recommend moving on to the nodes. The process is much the same:

- Start each node one at a time
- Check the logs on startup for warnings, errors, or failures
- Address issues one-by-one
- You can add the node to the workcell manager during testing to make it easier to evaluate status, run test actions, etc.

After you've gotten each of the nodes operational individually, we can move on to experiment applications.

## Experiment Applications

Finally, we bring it all together with the experiments. We recommend a two phased approach:

1. Validation Experiment(s): assuming you followed the advice in `# I. Preparing for an Upgrade -> Validation Experiments`, you can take advantage of these to validation experiments to test your newly upgrade managers and nodes working in concert, prior to running any production experiments.
2. Production Experiment(s): once you've validated the core functionality of the nodes and managers, you can update and test your production experiment(s) on the newly upgraded system. If possible, we recommend dry runs/simulated runs prior to full production runs

# III. Post-Upgrade Checklist

Finally, consult the following checklist after completing your upgrade:

- [ ] Bump Versions: bump versions in, for instance `pyproject.toml` files for any modified packages, nodes, definition files, etc.
- [ ] Version control: use a VCS, like Git, to track all changes made locally during development and testing. There should be no untracked local changes, and all changes should at the very least be pushed to a remote branch, if not merged to main and explictly tagged. For fixes/updates made to code managed by someone else, consider opening a pull request.
- [ ] Clean Pull: wherever possible, we recommend using upstream rather than local development copies of libraries or docker images. Being able to blow away local copies and pull from upstream helps ensure better disaster recovery and lower likelihood of "works on my machine" issues
- [ ] Open Bug Reports/Feature Requests: [open an issue](https://github.com/ad-sdl/madsci/issues) for any problems you encountered or improvements you want to see based on your upgrade/testing experience.
