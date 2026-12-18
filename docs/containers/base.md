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
<tr><td><div id="tag4745" onclick="CopyToClipboard('tag4745');return false;" class="tag-decoration">alpinevpn</div><div id="tag14947" onclick="CopyToClipboard('tag14947');return false;" class="tag-decoration">alpinevpn-fcbf9b2</div></td><td>Alpine 3.23</td><td><a href="https://github.com/hotio/base/commit/fcbf9b24d4f994c525f6e1a392cd73a4b23f6c2c" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/base/actions/runs/50107844163" target="_blank">2026-12-17 16:59:09</a></td></tr>
<tr><td><div id="tag24498" onclick="CopyToClipboard('tag24498');return false;" class="tag-decoration">noblevpn</div><div id="tag23150" onclick="CopyToClipboard('tag23150');return false;" class="tag-decoration">noblevpn-9725ee1</div></td><td>Ubuntu 24.04</td><td><a href="https://github.com/hotio/base/commit/9725ee12579ad520331a8aef1a6f0a92f17c2d8f" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/base/actions/runs/50236390817" target="_blank">2026-12-18 05:59:31</a></td></tr>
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
