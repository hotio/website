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
<tr><td><div id="tag2176" onclick="CopyToClipboard('tag2176');return false;" class="tag-decoration">nightly</div><div id="tag27241" onclick="CopyToClipboard('tag27241');return false;" class="tag-decoration">nightly-5dff64f</div><div id="tag8408" onclick="CopyToClipboard('tag8408');return false;" class="tag-decoration">nightly-c88bef59fcecbdb15b0ad07b7e4ba393d360ef51</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/5dff64f89cf2a50379c52f9bde1251e1858bb260" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/52716003949" target="_blank">2026-12-30 08:54:56</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag10349" onclick="CopyToClipboard('tag10349');return false;" class="tag-decoration">release</div><div id="tag12648" onclick="CopyToClipboard('tag12648');return false;" class="tag-decoration">release-de564d7</div><div id="tag12699" onclick="CopyToClipboard('tag12699');return false;" class="tag-decoration">release-5.0.0</div><div id="tag11371" onclick="CopyToClipboard('tag11371');return false;" class="tag-decoration">release-v5</div><div id="tag10663" onclick="CopyToClipboard('tag10663');return false;" class="tag-decoration">release-v5.0</div><div id="tag21193" onclick="CopyToClipboard('tag21193');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/de564d7359947f4c6d66718a1c3f4eae4aeb2ac3" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/52143460052" target="_blank">2026-12-27 17:14:57</a></td></tr>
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
