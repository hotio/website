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
<tr><td><div id="tag29919" onclick="CopyToClipboard('tag29919');return false;" class="tag-decoration">nightly</div><div id="tag32672" onclick="CopyToClipboard('tag32672');return false;" class="tag-decoration">nightly-39758d4</div><div id="tag23404" onclick="CopyToClipboard('tag23404');return false;" class="tag-decoration">nightly-4.0.0.5397</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/39758d4570899dab5eebef9bcaaed117f57ec77e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/53138469466" target="_blank">2027-01-01 12:28:31</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag30829" onclick="CopyToClipboard('tag30829');return false;" class="tag-decoration">release</div><div id="tag32663" onclick="CopyToClipboard('tag32663');return false;" class="tag-decoration">release-bf11182</div><div id="tag30343" onclick="CopyToClipboard('tag30343');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/bf1118212e4f50d33b5c110293fcad51ab435aac" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/53138449900" target="_blank">2027-01-01 12:28:19</a></td></tr>
<tr><td><div id="tag15021" onclick="CopyToClipboard('tag15021');return false;" class="tag-decoration">testing</div><div id="tag25429" onclick="CopyToClipboard('tag25429');return false;" class="tag-decoration">testing-518f442</div><div id="tag26378" onclick="CopyToClipboard('tag26378');return false;" class="tag-decoration">testing-4.0.0.5292</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/518f442964233ff3cd9a4e06682d5dd991e758ad" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/53138451554" target="_blank">2027-01-01 12:28:20</a></td></tr>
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
