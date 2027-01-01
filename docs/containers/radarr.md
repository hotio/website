---
hide:
  - toc
title: hotio/radarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/radarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/radarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/radarr/radarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag23188" onclick="CopyToClipboard('tag23188');return false;" class="tag-decoration">nightly</div><div id="tag3684" onclick="CopyToClipboard('tag3684');return false;" class="tag-decoration">nightly-806469f</div><div id="tag17085" onclick="CopyToClipboard('tag17085');return false;" class="tag-decoration">nightly-7.2.1.11190</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/806469fc6c1d6ecdae5373866a941970c20fb467" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/53176511180" target="_blank">2027-01-01 17:54:49</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag29356" onclick="CopyToClipboard('tag29356');return false;" class="tag-decoration">release</div><div id="tag1913" onclick="CopyToClipboard('tag1913');return false;" class="tag-decoration">release-872df5a</div><div id="tag8077" onclick="CopyToClipboard('tag8077');return false;" class="tag-decoration">release-7.1.2.11103</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/872df5aa2ad72d629008f88c37122ac724131342" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/53117855403" target="_blank">2027-01-01 09:14:01</a></td></tr>
<tr><td><div id="tag2354" onclick="CopyToClipboard('tag2354');return false;" class="tag-decoration">testing</div><div id="tag17857" onclick="CopyToClipboard('tag17857');return false;" class="tag-decoration">testing-261f62c</div><div id="tag27226" onclick="CopyToClipboard('tag27226');return false;" class="tag-decoration">testing-7.2.0.11156</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/261f62cf4c63aaea8de97192507fde0cd8a6af31" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/53117849240" target="_blank">2027-01-01 09:13:58</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="radarr" \
        -p 7878:7878 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="7878/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/radarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      radarr:
        container_name: radarr
        image: ghcr.io/hotio/radarr
        ports:
          - "7878:7878"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=7878/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
