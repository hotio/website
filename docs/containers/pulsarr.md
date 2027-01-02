---
hide:
  - toc
title: hotio/pulsarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/pulsarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/pulsarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jamcalli/pulsarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag14748" onclick="CopyToClipboard('tag14748');return false;" class="tag-decoration">release</div><div id="tag297" onclick="CopyToClipboard('tag297');return false;" class="tag-decoration">release-1df33d6</div><div id="tag5719" onclick="CopyToClipboard('tag5719');return false;" class="tag-decoration">release-1.2.0</div><div id="tag31026" onclick="CopyToClipboard('tag31026');return false;" class="tag-decoration">release-v1</div><div id="tag6607" onclick="CopyToClipboard('tag6607');return false;" class="tag-decoration">release-v1.2</div><div id="tag10132" onclick="CopyToClipboard('tag10132');return false;" class="tag-decoration">release-v1.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/pulsarr/commit/1df33d6ebd96a0d6989162efc00f44a700aeabbb" target="_blank">add tmdbApiKey</a></td><td><a href="https://github.com/hotio/pulsarr/actions/runs/53272326891" target="_blank">2027-01-02 08:28:33</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="pulsarr" \
        -p 3003:3003 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="3003/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/pulsarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      pulsarr:
        container_name: pulsarr
        image: ghcr.io/hotio/pulsarr
        ports:
          - "3003:3003"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=3003/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
