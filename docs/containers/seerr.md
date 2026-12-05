---
hide:
  - toc
title: hotio/seerr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/seerr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/seerr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/seerr-team/seerr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag12474" onclick="CopyToClipboard('tag12474');return false;" class="tag-decoration">nightly</div><div id="tag3040" onclick="CopyToClipboard('tag3040');return false;" class="tag-decoration">nightly-0afb283</div><div id="tag29662" onclick="CopyToClipboard('tag29662');return false;" class="tag-decoration">nightly-e460211e0f6e0bd43e2a5cd429d46267321a216f</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/seerr/commit/0afb28321bd5df7472f79ea19e01763f2ea287c2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/47081676033" target="_blank">2026-12-03 10:00:15</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag2934" onclick="CopyToClipboard('tag2934');return false;" class="tag-decoration">release</div><div id="tag22094" onclick="CopyToClipboard('tag22094');return false;" class="tag-decoration">release-b9fdae4</div><div id="tag4708" onclick="CopyToClipboard('tag4708');return false;" class="tag-decoration">release-3.5.2</div><div id="tag25535" onclick="CopyToClipboard('tag25535');return false;" class="tag-decoration">release-v3</div><div id="tag23120" onclick="CopyToClipboard('tag23120');return false;" class="tag-decoration">release-v3.5</div><div id="tag17488" onclick="CopyToClipboard('tag17488');return false;" class="tag-decoration">release-v3.5.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/seerr/commit/b9fdae4bc2bec0b7f64e70bf0bd2b255a4489e5d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/47579853474" target="_blank">2026-12-05 22:58:33</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="seerr" \
        -p 5055:5055 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5055/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/seerr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      seerr:
        container_name: seerr
        image: ghcr.io/hotio/seerr
        ports:
          - "5055:5055"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5055/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
