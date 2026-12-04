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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag2921" onclick="CopyToClipboard('tag2921');return false;" class="tag-decoration">release</div><div id="tag17233" onclick="CopyToClipboard('tag17233');return false;" class="tag-decoration">release-f10627c</div><div id="tag7321" onclick="CopyToClipboard('tag7321');return false;" class="tag-decoration">release-0.25.89</div><div id="tag5443" onclick="CopyToClipboard('tag5443');return false;" class="tag-decoration">release-v0</div><div id="tag29488" onclick="CopyToClipboard('tag29488');return false;" class="tag-decoration">release-v0.25</div><div id="tag16725" onclick="CopyToClipboard('tag16725');return false;" class="tag-decoration">release-v0.25.89</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/f10627cc0f0d697dc662079fc54bb66b24259245" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/47300667649" target="_blank">2026-12-04 08:47:50</a></td></tr>
<tr><td><div id="tag14179" onclick="CopyToClipboard('tag14179');return false;" class="tag-decoration">testing</div><div id="tag17602" onclick="CopyToClipboard('tag17602');return false;" class="tag-decoration">testing-f5ab414</div><div id="tag14817" onclick="CopyToClipboard('tag14817');return false;" class="tag-decoration">testing-0.25.89</div><div id="tag15441" onclick="CopyToClipboard('tag15441');return false;" class="tag-decoration">testing-v0</div><div id="tag11826" onclick="CopyToClipboard('tag11826');return false;" class="tag-decoration">testing-v0.25</div><div id="tag26250" onclick="CopyToClipboard('tag26250');return false;" class="tag-decoration">testing-v0.25.89</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/f5ab4148db8db6b055af11254fc2dcd1288c222e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/47300671387" target="_blank">2026-12-04 08:47:51</a></td></tr>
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
