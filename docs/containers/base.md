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
<tr><td><div id="tag21567" onclick="CopyToClipboard('tag21567');return false;" class="tag-decoration">alpinevpn</div><div id="tag27908" onclick="CopyToClipboard('tag27908');return false;" class="tag-decoration">alpinevpn-1440d20</div></td><td>Alpine 3.23</td><td><a href="https://github.com/hotio/base/commit/1440d20df94b56baa561c3684fde70fadba757d5" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/base/actions/runs/49315689533" target="_blank">2026-12-14 14:59:02</a></td></tr>
<tr><td><div id="tag19983" onclick="CopyToClipboard('tag19983');return false;" class="tag-decoration">noblevpn</div><div id="tag3502" onclick="CopyToClipboard('tag3502');return false;" class="tag-decoration">noblevpn-02d7217</div></td><td>Ubuntu 24.04</td><td><a href="https://github.com/hotio/base/commit/02d721759bf322f64406ed8457208059960a24bd" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/base/actions/runs/49725392908" target="_blank">2026-12-16 05:18:49</a></td></tr>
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
