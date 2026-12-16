---
hide:
  - toc
title: hotio/jackett
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/jackett){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/jackett){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jackett/jackett){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag22715" onclick="CopyToClipboard('tag22715');return false;" class="tag-decoration">release</div><div id="tag9763" onclick="CopyToClipboard('tag9763');return false;" class="tag-decoration">release-ecac1f5</div><div id="tag13024" onclick="CopyToClipboard('tag13024');return false;" class="tag-decoration">release-0.25.188</div><div id="tag26122" onclick="CopyToClipboard('tag26122');return false;" class="tag-decoration">release-v0</div><div id="tag6458" onclick="CopyToClipboard('tag6458');return false;" class="tag-decoration">release-v0.25</div><div id="tag18779" onclick="CopyToClipboard('tag18779');return false;" class="tag-decoration">release-v0.25.188</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/ecac1f56586af085d84a934df9f280db78de2120" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/49862370054" target="_blank">2026-12-16 17:41:47</a></td></tr>
<tr><td><div id="tag24275" onclick="CopyToClipboard('tag24275');return false;" class="tag-decoration">testing</div><div id="tag7589" onclick="CopyToClipboard('tag7589');return false;" class="tag-decoration">testing-fad3d06</div><div id="tag2747" onclick="CopyToClipboard('tag2747');return false;" class="tag-decoration">testing-0.25.188</div><div id="tag12019" onclick="CopyToClipboard('tag12019');return false;" class="tag-decoration">testing-v0</div><div id="tag10395" onclick="CopyToClipboard('tag10395');return false;" class="tag-decoration">testing-v0.25</div><div id="tag23422" onclick="CopyToClipboard('tag23422');return false;" class="tag-decoration">testing-v0.25.188</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/fad3d06e02cc6f8337ba93a436aebd7f7a26c775" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/49933717833" target="_blank">2026-12-16 23:39:32</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="jackett" \
        -p 9117:9117 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9117/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/jackett
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      jackett:
        container_name: jackett
        image: ghcr.io/hotio/jackett
        ports:
          - "9117:9117"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9117/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
