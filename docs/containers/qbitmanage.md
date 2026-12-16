---
hide:
  - toc
title: hotio/qbitmanage
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/StuffAnThings/qbit_manage){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag29452" onclick="CopyToClipboard('tag29452');return false;" class="tag-decoration">nightly</div><div id="tag11922" onclick="CopyToClipboard('tag11922');return false;" class="tag-decoration">nightly-b543340</div><div id="tag8251" onclick="CopyToClipboard('tag8251');return false;" class="tag-decoration">nightly-28776f444715ed400eccca54b4ea0c5e668dc359</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/b5433405af4106901879fa7527dcd29540d4adc7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/49862982923" target="_blank">2026-12-16 17:44:42</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag12638" onclick="CopyToClipboard('tag12638');return false;" class="tag-decoration">release</div><div id="tag27608" onclick="CopyToClipboard('tag27608');return false;" class="tag-decoration">release-8bf3873</div><div id="tag5756" onclick="CopyToClipboard('tag5756');return false;" class="tag-decoration">release-5.0.0</div><div id="tag5016" onclick="CopyToClipboard('tag5016');return false;" class="tag-decoration">release-v5</div><div id="tag7602" onclick="CopyToClipboard('tag7602');return false;" class="tag-decoration">release-v5.0</div><div id="tag3930" onclick="CopyToClipboard('tag3930');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/8bf38739aec157828f6d3ad2dbb6612b55a53a00" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/49318097255" target="_blank">2026-12-14 15:10:04</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="qbitmanage" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/qbitmanage
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      qbitmanage:
        container_name: qbitmanage
        image: ghcr.io/hotio/qbitmanage
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
