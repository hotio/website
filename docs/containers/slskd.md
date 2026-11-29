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
<tr><td><div id="tag2330" onclick="CopyToClipboard('tag2330');return false;" class="tag-decoration">nightly</div><div id="tag12870" onclick="CopyToClipboard('tag12870');return false;" class="tag-decoration">nightly-6773d40</div><div id="tag11741" onclick="CopyToClipboard('tag11741');return false;" class="tag-decoration">nightly-0.26.2.65534-7511ba8a</div></td><td>Canary releases</td><td><a href="https://github.com/hotio/slskd/commit/6773d40004966a220dce9012d6cf6cc4f1c815e1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/slskd/actions/runs/46206204294" target="_blank">2026-11-29 00:24:08</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27796" onclick="CopyToClipboard('tag27796');return false;" class="tag-decoration">release</div><div id="tag7434" onclick="CopyToClipboard('tag7434');return false;" class="tag-decoration">release-5d55116</div><div id="tag29799" onclick="CopyToClipboard('tag29799');return false;" class="tag-decoration">release-0.26.2</div><div id="tag19957" onclick="CopyToClipboard('tag19957');return false;" class="tag-decoration">release-v0</div><div id="tag1047" onclick="CopyToClipboard('tag1047');return false;" class="tag-decoration">release-v0.26</div><div id="tag21410" onclick="CopyToClipboard('tag21410');return false;" class="tag-decoration">release-v0.26.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/slskd/commit/5d55116753d048e1f93477221719ee35c9b3fc51" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/slskd/actions/runs/46095187965" target="_blank">2026-11-28 01:51:19</a></td></tr>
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
