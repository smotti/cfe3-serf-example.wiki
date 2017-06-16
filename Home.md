# Decentralized Infrastructure with CFEngine3 and Serf

**Note this was done around two years ago, back then I couldn't find a similar
setup in the CFE3 community or elsewhere.**

Reading Mark Burgess's book [In Search of Certainty](https://www.amazon.com/Search-Certainty-Science-Information-Infrastructure/dp/1491923075/ref=cm_cr_arp_d_product_top?ie=UTF8) I got inspired to build
a fully decentralized cloud infrastructure, with self-healing capabilities and that
can scale to several thousand nodes, requiring as few administrators as possible
(due to very limited human resources at the company I built it for). The end
result is a pretty simple and lightweight setup.

The initial infrastructure used a kind of centralized approach ("kind of"
because the only purpose for the master is to provide files to client nodes,
besides that they aren't dependend on it; you may also refer to [here](https://cfengine.com/product/benefits/#scalability) for
more about this) by having a CFE3  master node to which client nodes connect
to get new policies. But I wanted to get rid of the need of the master node(s).

Where do the CFE3 nodes get their policies from, if there are no masters? 
From AWS S3 or any other cloud provider block storage. By doing so we can
laverage the existing cloud provider infrastructure and each node, even if in
a private subnet, can access it. This way we don't need to build our own
cluster of CFE3 master nodes.

One major drawback of CFE3 is that it doesn't come with orchestration out of
the box (at least the community edition). But for this [serf](https://www.serf.io/) can be used as
a simple and lightweight solution.

Serf allows us to build a decentralized cluster of nodes, where each node
communicates with a group of other nodes within the cluster, via a [gossip
protocol](https://www.serf.io/docs/internals/gossip.html) on top of UDP. This gossiping allows CFE3 nodes to become aware of
their environment and act on changes, within the environment, immediately by
evaluating its promises.

Now that we have a rough idea and a big picture lets dive into some details.

**Note that changing internal CFE3 files should be done with care. Also care has
to be taken while updating to newer versions, when you have customized the
internal policies.**
**Note that almost all promises regarding the enterprise version of CFE3 have
been removed from the examples provided here (including the [GitHub repository](https://github.com/smotti/cfe3-serf-example)).
This was done because we only use the community edition, of performance reasons
and because there's just no need for all these additional policies, if all that
is ever used is the community edition.**

## Being his own master (Autonomous CFE3 nodes)

Every node in the cluster is an autonomous CFE3 node, and thus its own master. 
Being its own master also requires the capability of updating policy files.
The policy files are stored on the cloud providers block storage, so we need to
provide our own update policy for CFE3. Because the default policy only allows
to update either from local masterfiles or a remote master node (at least the
community edition).

The top level update policy `masterfiles/update.cf` doesn't evaluate any default
enterprise policies and instead evaluates our custom update policies:

```
body common control
{
      bundlesequence => {
                          "update_def",
                          "cfe_internal_update_workflow",
      };

      ...
}

...
```

To `masterfiles/controls/update_def.cf` we add some additional `classes` and
`vars` promises:

```
bundle common update_def
{
  classes:

    ...

    any::

      "daily_inputs_sync_with_purge"
        comment    => "Purge inputs daily",
        scope      => "namespace",
        expression => splayclass("${sys.host}", "daily");

      # Update masterfiles from remote repository    
      "cfengine_internal_masterfiles_update" expression => "any";

  vars:

    policy_server|am_policy_hub::
      "modules"
        comment => "Modules required for a minimum working system",
        slist   => { "cf-manifest" };   

    any::
      "policy_servers" slist => { "127.0.0.1" };
      "masterfiles_update_script"
        comment => "Script to use to pull masterfiles from remote repository",
        string  => "${sys.inputdir}/tools/update_masterfiles.sh";
      "masterfiles_update_script_args"
        comment => "Example script takes only one arg, a AWS S3 Bucket name",
        string  => "MY-AWS-S3-BUCKET";
      "modules_path"
        comment => "Where to find modules on the policy server",
        string  => "${sys.workdir}/modules";
      "inputs_manifest"
        comment => "Manifest file to determine what inputs to download",
        string  => "manifest.txt";
      "cfengine_procs"
        comment => "CFEngine processes to start or restart",
        slist   => { "cf-serverd", "cf-execd", "cf-monitord" };
      "cfengine_service"
        comment => "Name of the systems cfengine service",
        string  => "cfengine3";
  ...

}
```

Note we use `cf-manifest` for a more efficient approach to update the policies.
It was written by Neil Watson and is used by his [Evolve CFEngine Library](https://github.com/neilhwatson/evolve_cfengine_freelib).
Pulling the new policies from the block storage is handled by the script
`${sys.inputdir}/tools/update_masterfiles.sh`. This way the actual location
isn't hardcoded into CFE3 promises and the source can be updated by just
changing the script.

The whole update procedure is defined in `masterfiles/cfe_internal/update/update_workflow.cf`:

```

bundle agent cfe_internal_update_workflow
{
  files:

    "${sys.inputdir}/tools/${def.tools}"
      comment => "Ensure tools are executable",
      perms   => mog("700", "root", "root");

  methods:

    cfengine_internal_masterfiles_update.am_policy_hub::
      "update masterfiles from remote repo"
        usebundle => cfe_internal_update_from_repository;

    am_policy_hub::
      "Build new manifest.txt"
        comment   => "Build/Update the manifest.txt",
        handle    => "cfe_internal_update_workflow_methods_build_manifest",
        usebundle => cfe_internal_update_build_manifest;
      "update policies by local copying files"
        depends_on => { "cfe_internal_update_workflow_methods_build_manifest" },
        usebundle  => cfe_internal_update_policy_local;

    !am_policy_hub:: 
      "update policies"
        usebundle => cfe_internal_update_policy;

    any::
      "Start processes"
        usebundle  => cfe_internal_update_start_service;
}
```

The bundles `cfe_internal_update_policy_local` and `cfe_internal_update_policy`
are very similar. They differ in where they copy masterfiles from, the former
copies them from `${sys.workdir}/masterfiles` while the latter copies them from
`@{update_def.policy_servers}`. Another difference is the fact that the former
doesn't have a promise for modules, because they reside in `${sys.workdir}/modules`
and should be already taken care of by the script that fetches the CFE3 files
from the remote repository. So the former policy is used by autonomous nodes that
are their own master. Here again credit to Neil Watson, that provided the
foundation for these policies as found [here](https://github.com/neilhwatson/evolve_cfengine_freelib/blob/master/masterfiles/lib/EFL/efl_update.cf).

Of course there are more promises involved, but the once we looked at are the
most important to show how we can update CFE3 policies from any remote location
by any means we see fit. If you want to dive deeper check out the
[repository]().

## Happy Gossiping (Decentralized Cluster with Serf)

[Serf](https://www.serf.io/) is a lightweight cluster membership tool by [HashiCorp](https://www.hashicorp.com/) that also
underlies [Consul](https://www.consul.io/). It's written in [Go](https://golang.org/) and thus can be installed by just
dropping a standalone binary.

Serf exposes a small event interface to which we can attach scripts to perform
desired actions. For example if a member joins/leaves a cluster an event is
triggered and when it is triggered serf calls the specified script. This can
be used to evaluate CFE3 policies immediately instead of waiting for the next
scheduled run. Though for our purposes we don't use the event feature, what we
do is parse the member list, that serf gives us, and make it available to CFE3.
So that we can use this information within our policies (promises). An example
why we want to do this is: when a new application instance joins the cluster,
all the application load balancers need to adjust their configuration to
forward traffic to the new instance, so we need the IP address and maybe other
information of the new instance (serf supports tags to share information among
members).

The following script (located at `modules/serf-members.py`) produces a JSON
string that follows the [Ansible Inventory Script Conventions](http://docs.ansible.com/ansible/dev_guide/developing_inventory.html), thus you can
also use it for [Ansible](https://www.ansible.com/).

```
#!/usr/bin/env python2.7

from subprocess import check_output, CalledProcessError
from sys import argv, exit
from argparse import ArgumentParser
from io import open
import json
import os.path


def get_memberlist(serf_path):
    """ Get a list of serf members. """
    try:
        if os.path.isfile(serf_path):
            output = check_output([serf_path, "members"]).split("\n")[:-1]
        else:
            print("Couldn't find {}".format(serf_path))
            exit(1)
    except (CalledProcessError, OSError) as e:
        print("Failed to get member list: {}".format(repr(e)))
        exit(1)

    return output


def parse_memberlist(memberlist):
    """ 
    Parse the list of serf members by turning it into a dict.
    See ansibles docs for developing dynamic inventory sources for more details.
    """
    parsed = {"_meta": {"hostvars": {}}}
    alive = list()
    left = list()
    failed = list()
    for member in memberlist:
        member = member.split()
        tags = member[3].split(",")
        tagsdict = dict()
        for tag in tags:
            tag_split = tag.split("=")
            tagsdict.update(dict({tag_split[0] : tag_split[1]}))
            if not parsed.has_key("tag_{}_{}_{}".format(
                tag_split[0], tag_split[1], member[2])):
                parsed.update(
                    dict(
                        {
                            "tag_{}_{}_{}".\
                            format(
                                tag_split[0], tag_split[1], member[2]) : list()}))
            parsed[
                    "tag_{}_{}_{}".\
                    format(tag_split[0], tag_split[1], member[2])
                ].\
                append(
                    {"ip": member[1].split(":")[0], "name": member[0]})

        if member[2] == "alive":
            alive.append({"ip": member[1].split(":")[0], "name": member[0], "tags": tagsdict})
        elif member[2] == "left":
            left.append({"ip": member[1].split(":")[0], "name": member[0], "tags": tagsdict})
        else:
            failed.append({"ip": member[1].split(":")[0], "name": member[0], "tags": tagsdict})

        parsed["_meta"]["hostvars"].update(
            dict(
                {
                    member[1].split(":")[0] : 
                    dict(
                        {
                            "name": member[0],
                            "ip": member[1].split(":")[0],
                            "port": member[1].split(":")[1],
                            "state": member[2],
                            "tags": tagsdict})}))

    parsed.update(dict({"alive": alive}))
    parsed.update(dict({"left": left}))
    parsed.update(dict({"failed": failed}))
    return parsed


if __name__ == "__main__":
    # Parse cmdline arguments.
    parser = ArgumentParser(description="Dump serf memberlist in JSON")
    parser.add_argument(
        "-s", dest="serf_path", default="serf",
        help = "If serf is not on your path, provide the full path to it here")
#    parser.add_argument("output", metavar="OUT", type=str,
#        help = "The path to a file to write the JSON formatted list to")

    args = parser.parse_args()

    # Get a list of members and parse it.
    memberlist = parse_memberlist(get_memberlist(args.serf_path))

    print(
        json.dumps(
            memberlist, ensure_ascii = False, indent = 2, sort_keys = True))
```

An example output:

```
TODO
```

To generate the memberlist we use the following CFE3 policy `masterfiles/policies/serf_member.cf`:

```
bundle agent serf_member
{
  meta:

    "purpose" string => "Ensure serf is present and memberlist is created";

  methods:

    "ensure serf"
      comment   => "Ensure serf is present",
      handle    => "serf_member_methods_ensure_serf",
      usebundle => serf_member_ensure_serf;
    "ensure memberlist"
      comment    => "Ensure a memberlist of all members in the serf cluster is created",
      depends_on => { "serf_member_methods_ensure_serf" },
      usebundle  => serf_member_build_memberlist;
}
```

The bundle `serf_member_ensure_serf` takes care of putting serf in place and
configuring it as specified. After that `serf_member_build_memberlist` executes
serf and stores the memberlist at `${sys.workdir}/state/member_list.json`.

Now we can parse it (as an example):

```
bundle common policies_g
{
  classes:
    "serf_memberlist_exists"
      expression => fileexists(${serf_memberlist});

  vars:
    "cfg"
      comment    => "Different systems settings",
      data       => '{"database": {"host": "192.168.11.124",
                                   "port": 5432,
                                   "user": "dbuser",
                                   "password": "dbpass",
                                   "db": "somedatabase"}';
    "serf_memberlist"
      string => "${sys.workdir}/state/member_list.json";
    "node_ips"
      comment => "This list is used by serf to join the cluster.",
      slist   => { "192.168.11.123" };
    
    serf_memberlist_exists::
      "members"
        data => readdata(${serf_memberlist}, "auto");
      "cfg"
        commnet => "Merge serf memberlist for easy access by other bundles",
        data    => mergedata("cfg", "members");

      # A list of ips of all serf members
      "all_nodes"
        data => mergedata("cfg[_meta][hostvars]");
      "all_nodes_str"
        string => format("'%S'", all_nodes);
      "filter"
        string => "'keys'";
      "ips"
        data => parsejson(
          execresult("echo ${all_nodes_str} | ${def.jq} ${filter}", "useshell"));
      "node_ips"
        data => mergedata("node_ips", "ips");
}
```

Note that we use [jq](https://stedolan.github.io/jq/) here (as indicated by `${def.jq}`, which references
the path to the binary) to filter the member list. We also use `jq` in the
following examples. I highly recommend it if you need to work with JSON data
on the command line and if the embedded CFE3 functions/bundles don't provide the
required capabilites you need to parse JSON data.

An example to access the memberlist from other bundles:

```
bundle agent example
{
  vars:
    "memcached_alive"
      data => mergedata("policies_g.cfg[tag_role_memcached_alive]");
    "memcached_alive_str"
      string => format("'%S'", memcached_alive);
    "filter"
      string => "'.[] | {memcached: [{ip: .ip}]}'";
    "memcached"
      data => parsejson(
        execresult("echo ${memcached_alive_str} | ${def.jq} ${filter}", "useshell"));
}
```

The above creates the equivalent of a JSON map that looks as follows:

```
{ "memcached": [
    {"ip": "192.168.11.134"},
    {"ip": "192.168.11.135"}
  ]
}
```

This can be used for example to dynamically change a configuration file of
a service that needs access to a cluster of memcached instances. The following
examples uses [mustache templating](https://cfengine.com/learn/edit-files-configurations/) for the configuration file:

```
{
  ...

  ; Memcache (used for sessions)
  :memcache {
    :hosts "{{#memcached}}{{ip}}:11211,{{//memcached}}"
  }

  ...
}

=== Result

{
  ...

  ; Memcache (used for sessions)
  :memcache {
    :hosts "192.168.11.134:11211,192.168.11.135:11211,"
  }
```

For a full working example take a look at the [GitHub repository](https://github.com/smotti/cfe3-serf-example).
