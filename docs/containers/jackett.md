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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag26434" onclick="CopyToClipboard('tag26434');return false;" class="tag-decoration">release</div><div id="tag18091" onclick="CopyToClipboard('tag18091');return false;" class="tag-decoration">release-e0addaa</div><div id="tag5391" onclick="CopyToClipboard('tag5391');return false;" class="tag-decoration">release-0.25.282</div><div id="tag18010" onclick="CopyToClipboard('tag18010');return false;" class="tag-decoration">release-v0</div><div id="tag8087" onclick="CopyToClipboard('tag8087');return false;" class="tag-decoration">release-v0.25</div><div id="tag17567" onclick="CopyToClipboard('tag17567');return false;" class="tag-decoration">release-v0.25.282</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/e0addaa6b148e675d8379516591f14ce411ae63f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/51919210429" target="_blank">2026-12-26 08:03:36</a></td></tr>
<tr><td><div id="tag29206" onclick="CopyToClipboard('tag29206');return false;" class="tag-decoration">testing</div><div id="tag26852" onclick="CopyToClipboard('tag26852');return false;" class="tag-decoration">testing-ea2fd49</div><div id="tag28022" onclick="CopyToClipboard('tag28022');return false;" class="tag-decoration">testing-0.25.282</div><div id="tag5506" onclick="CopyToClipboard('tag5506');return false;" class="tag-decoration">testing-v0</div><div id="tag32526" onclick="CopyToClipboard('tag32526');return false;" class="tag-decoration">testing-v0.25</div><div id="tag29207" onclick="CopyToClipboard('tag29207');return false;" class="tag-decoration">testing-v0.25.282</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/ea2fd497d9722413585abc63da9951bb0d01c052" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/51919207928" target="_blank">2026-12-26 08:03:35</a></td></tr>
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
