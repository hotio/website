---
hide:
  - toc
title: hotio/slskd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/slskd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/slskd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project (GNU AGPL-3.0 license)](https://github.com/slskd/slskd){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag3081" onclick="CopyToClipboard('tag3081');return false;" class="tag-decoration">nightly</div><div id="tag28882" onclick="CopyToClipboard('tag28882');return false;" class="tag-decoration">nightly-fbdd475</div><div id="tag13752" onclick="CopyToClipboard('tag13752');return false;" class="tag-decoration">nightly-0.26.2.65534-b1d03f9f</div></td><td>Canary releases</td><td><a href="https://github.com/hotio/slskd/commit/fbdd47514b04eed1a007617f038bdcce044031bf" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/slskd/actions/runs/52636283929" target="_blank">2026-12-29 23:24:02</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag23916" onclick="CopyToClipboard('tag23916');return false;" class="tag-decoration">release</div><div id="tag24716" onclick="CopyToClipboard('tag24716');return false;" class="tag-decoration">release-e746ed6</div><div id="tag21095" onclick="CopyToClipboard('tag21095');return false;" class="tag-decoration">release-0.26.2</div><div id="tag3864" onclick="CopyToClipboard('tag3864');return false;" class="tag-decoration">release-v0</div><div id="tag7371" onclick="CopyToClipboard('tag7371');return false;" class="tag-decoration">release-v0.26</div><div id="tag4117" onclick="CopyToClipboard('tag4117');return false;" class="tag-decoration">release-v0.26.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/slskd/commit/e746ed650be4e172b3f21e9e157267b1a289f6b4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/slskd/actions/runs/51929607004" target="_blank">2026-12-26 09:40:56</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="slskd" \
        -p 5030:5030 \
        -p 5031:5031 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5030/tcp,5031/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/slskd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      slskd:
        container_name: slskd
        image: ghcr.io/hotio/slskd
        ports:
          - "5030:5030"
          - "5031:5031"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5030/tcp,5031/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
