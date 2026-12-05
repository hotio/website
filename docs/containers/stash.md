---
hide:
  - toc
title: hotio/stash
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/stash){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/stash){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/stashapp/stash){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag21985" onclick="CopyToClipboard('tag21985');return false;" class="tag-decoration">nightly</div><div id="tag10682" onclick="CopyToClipboard('tag10682');return false;" class="tag-decoration">nightly-ad4361c</div><div id="tag8768" onclick="CopyToClipboard('tag8768');return false;" class="tag-decoration">nightly-0e47cb0f454cead444499930c5c54ec559a221c0</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/ad4361cbbc63ecd0a51e6732e80ee5ba847ba34e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47548635440" target="_blank">2026-12-05 17:34:30</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18383" onclick="CopyToClipboard('tag18383');return false;" class="tag-decoration">release</div><div id="tag5162" onclick="CopyToClipboard('tag5162');return false;" class="tag-decoration">release-56f037d</div><div id="tag31214" onclick="CopyToClipboard('tag31214');return false;" class="tag-decoration">release-0.32.0</div><div id="tag16246" onclick="CopyToClipboard('tag16246');return false;" class="tag-decoration">release-v0</div><div id="tag12344" onclick="CopyToClipboard('tag12344');return false;" class="tag-decoration">release-v0.32</div><div id="tag2695" onclick="CopyToClipboard('tag2695');return false;" class="tag-decoration">release-v0.32.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/56f037d2b8e5b938f67f5ea968007a28519b5be6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47297731488" target="_blank">2026-12-04 08:27:40</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="stash" \
        -p 9999:9999 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9999/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/stash
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      stash:
        container_name: stash
        image: ghcr.io/hotio/stash
        ports:
          - "9999:9999"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9999/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
