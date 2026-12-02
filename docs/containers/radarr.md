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
<tr><td><div id="tag21855" onclick="CopyToClipboard('tag21855');return false;" class="tag-decoration">nightly</div><div id="tag4962" onclick="CopyToClipboard('tag4962');return false;" class="tag-decoration">nightly-dc813fc</div><div id="tag16848" onclick="CopyToClipboard('tag16848');return false;" class="tag-decoration">nightly-7.1.1.10996</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/dc813fc848830eb2c18c44d16ffbec3ecc84dfcd" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/46783980710" target="_blank">2026-12-02 01:02:35</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag13289" onclick="CopyToClipboard('tag13289');return false;" class="tag-decoration">release</div><div id="tag8728" onclick="CopyToClipboard('tag8728');return false;" class="tag-decoration">release-1165bcf</div><div id="tag10686" onclick="CopyToClipboard('tag10686');return false;" class="tag-decoration">release-7.0.3.10918</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/1165bcf6a57fed3a7030297d571f7da3550c9472" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/46783981274" target="_blank">2026-12-02 01:02:35</a></td></tr>
<tr><td><div id="tag12545" onclick="CopyToClipboard('tag12545');return false;" class="tag-decoration">testing</div><div id="tag26753" onclick="CopyToClipboard('tag26753');return false;" class="tag-decoration">testing-35348ae</div><div id="tag18721" onclick="CopyToClipboard('tag18721');return false;" class="tag-decoration">testing-7.1.0.10948</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/35348aee5e83e35c711177cc3dde57a02018470e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/46997623572" target="_blank">2026-12-02 23:46:22</a></td></tr>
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
