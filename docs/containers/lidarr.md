---
hide:
  - toc
title: hotio/lidarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/lidarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/lidarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/lidarr/lidarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag1508" onclick="CopyToClipboard('tag1508');return false;" class="tag-decoration">nightly</div><div id="tag19173" onclick="CopyToClipboard('tag19173');return false;" class="tag-decoration">nightly-4fc1c0f</div><div id="tag20256" onclick="CopyToClipboard('tag20256');return false;" class="tag-decoration">nightly-4.0.0.5326</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/4fc1c0f9d6aa052bb2ab889a29ea572e5b6b05d7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/51929413907" target="_blank">2026-12-26 09:39:08</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag4139" onclick="CopyToClipboard('tag4139');return false;" class="tag-decoration">release</div><div id="tag18095" onclick="CopyToClipboard('tag18095');return false;" class="tag-decoration">release-1c487b2</div><div id="tag11977" onclick="CopyToClipboard('tag11977');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/1c487b23e99d7410c2f2756382cb54237f729524" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/51929415840" target="_blank">2026-12-26 09:39:09</a></td></tr>
<tr><td><div id="tag31213" onclick="CopyToClipboard('tag31213');return false;" class="tag-decoration">testing</div><div id="tag3283" onclick="CopyToClipboard('tag3283');return false;" class="tag-decoration">testing-6cabe4d</div><div id="tag23585" onclick="CopyToClipboard('tag23585');return false;" class="tag-decoration">testing-4.0.0.5292</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/6cabe4d4657d74cacbeb8ff501c43b0d4dba8cf8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/51929429938" target="_blank">2026-12-26 09:39:18</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="lidarr" \
        -p 8686:8686 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8686/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/lidarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      lidarr:
        container_name: lidarr
        image: ghcr.io/hotio/lidarr
        ports:
          - "8686:8686"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8686/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
