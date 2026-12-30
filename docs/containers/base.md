---
hide:
  - toc
title: hotio/base
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/base){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/base){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag3558" onclick="CopyToClipboard('tag3558');return false;" class="tag-decoration">alpinevpn</div><div id="tag18758" onclick="CopyToClipboard('tag18758');return false;" class="tag-decoration">alpinevpn-39ec8d0</div></td><td>Alpine 3.25</td><td><a href="https://github.com/hotio/base/commit/39ec8d0ff88bfcd3be1e3761cf80f2f2f1368dd1" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/base/actions/runs/52682402626" target="_blank">2026-12-30 04:53:25</a></td></tr>
<tr><td><div id="tag13597" onclick="CopyToClipboard('tag13597');return false;" class="tag-decoration">noblevpn</div><div id="tag13750" onclick="CopyToClipboard('tag13750');return false;" class="tag-decoration">noblevpn-c349643</div></td><td>Ubuntu 24.04</td><td><a href="https://github.com/hotio/base/commit/c3496438df29448150e6927e7fbf96504b367d5d" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/base/actions/runs/52584822594" target="_blank">2026-12-29 18:22:25</a></td></tr>
<tr><td><div id="tag2799" onclick="CopyToClipboard('tag2799');return false;" class="tag-decoration">resolutevpn</div><div id="tag30854" onclick="CopyToClipboard('tag30854');return false;" class="tag-decoration">resolutevpn-f5f7499</div></td><td>Ubuntu 26.04</td><td><a href="https://github.com/hotio/base/commit/f5f749940a6dd3f2a1dd3161ae8f472929abfacb" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/base/actions/runs/52584870442" target="_blank">2026-12-29 18:22:41</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="base" \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/base:alpinevpn
    ```

=== "compose"

    ```yaml linenums="1"
    services:
      base:
        container_name: base
        image: ghcr.io/hotio/base:alpinevpn
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
        volumes:
          - /<host_folder_config>:/config
    ```

This image is the base image for all other application images, however it can be used as a standalone VPN image for other images to attach to.

--8<-- "includes/wireguard.md"
